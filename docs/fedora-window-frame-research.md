# Fedora 外框与 Windows 式标题栏：源码调研

**结论：不改可执行文件，没有现成的 RPM、`.desktop` 或启动开关能让当前 Fedora 版使用 Windows 式集成标题栏。** 当前 GNOME Wayland 会话不提供 `xdg-decoration`；正常窗口外的标题栏、细边线和缩放区来自随二进制编译的 winit/sctk-adwaita，而 Windows 版另有 Win32 `CustomFrame`。如果只嫌细边线或阴影难看，可以只改 GNOME 这条客户端装饰的绘制；如果想把最小化、最大化和关闭按钮移入应用栏，则需要窗口平台和布局的小范围改动，不必改业务代码。

## 范围与本仓库入口

- 依据根 [`Cargo.toml:76`](../Cargo.toml#L76) 固定的 Rune [4d8df909ffc633b09edcb3bfa43d5d386c191716][rune-rev]。本机 Cargo 缓存没有该提交；从 GitHub 成功按完整 SHA 获取。以下 Rune、vendored winit `0.30.13` 和 sctk-adwaita `0.10.1` 源码都来自该提交，不是 crates.io 同版本的替代源码（[`Cargo.toml:107–113`](../Cargo.toml#L107-L113)、[`Cargo.lock:5596–5604`](../Cargo.lock#L5596-L5604)、[`7543–7546`](../Cargo.lock#L7543-L7546)）。
- [`package-linux.sh:21–25`](../apps/desktop/scripts/package-linux.sh#L21-L25) 把已编译的 ELF 装进 staging；[AppImage](../apps/desktop/scripts/package-linux.sh#L57-L66)、[RPM](../apps/desktop/scripts/package-linux.sh#L75-L97) 和 [DEB](../apps/desktop/scripts/package-linux.sh#L159-L162) 都从这一目录取同一个程序。[`.desktop` 的 `Exec=opencode-rune`](../apps/desktop/scripts/package-linux.sh#L47-L55) 没有传装饰参数。
- [`lib.rs:209–236`](../apps/desktop/src/lib.rs#L209-L236) 已经对主窗口传入 `Titlebar` 及 `Chrome`；[工作区窗口](../apps/desktop/src/workspace/windows/open.rs#L199-L216) 也复用这里。窗口外框与应用内标题行是两层：`chrome.rs` 的[高度常量](../apps/desktop/src/shell/view/chrome.rs#L14-L28)和[布局分支](../apps/desktop/src/shell/view/chrome.rs#L101-L113)用编译期 Windows 分支保留名义 44 pt 的标题行，非 Windows 的常规宽度布局则只有顶部标签模式保留 36 pt 行；[`titlebar.rs:24–62`](../apps/desktop/src/shell/view/titlebar.rs#L24-L62) 和 [Rune Kit 的 `WindowTitlebar`][kit-titlebar] 消费 `ChromeInsets`、排布应用内控件，不会生成系统窗口按钮。[`view/mod.rs:245–250`](../apps/desktop/src/shell/view/mod.rs#L245-L250) 所称的 “frame” 则是窗口**内容里**会话面板的 10 pt 圆角和阴影，和窗口外装饰不是一回事。
- 官方 Electron 版在本仓库参考的 `f90047ff14` 同样只对 `win32` 设置 [`frame=false`、`titleBarStyle="hidden"`、`titleBarOverlay`][official-window]；Linux 返回默认窗口选项。[官方标题栏][official-titlebar] 的 Windows 名义尺寸是 44 pt 高、138 pt 按钮区。这个 fork 的修改目标是有意改变 Linux 展示，不是修复 RPM 把 Windows 设定丢掉的问题。

## 两条路径为何不同

**Windows 并非裸窗口。** Rune 在窗口显示前安装 Win32 [`CustomFrame`][rune-create]，保留 window styles 和系统缩放、贴靠、菜单；`WM_NCCALCSIZE` 将原标题区划给客户端，保留侧面和底部的系统缩放边，上缘由 `WM_NCHITTEST` 补回。Rune 自己画 Windows 风格按钮（每个名义 46 pt）；命中仍是 Win32 `HTMINBUTTON`、`HTMAXBUTTON`、`HTCLOSE`，其中 `HTMAXBUTTON` 是 Windows 11 最大化按钮上 Snap Layouts 的入口。Windows 11 还可由系统在客户端区上画 1 px 边线，不是完全没有外缘。[Win32 机制][rune-win32] · [命中代码][rune-win32-hit] · [按钮绘制和动作][rune-caption]

**Linux 的 `Titlebar` 只是同一套 API，不是同一套实现。** `Chrome::full_size_content`、`traffic_lights` 等窗口外观选项是 macOS 侧的；Linux 没有 Windows 的 `CustomFrame` 或 `Caption`。`sync_chrome_core` 在 Linux 产生 `ChromeInsets { leading: 0, trailing: 0, height: 0 }`；改变 `Titlebar` 高度、`controls(false)` 或 `Cx::caption_color` 不会改变 winit/窗口管理器所画的外框。正常窗口的 `WindowOptions::borderless` 默认 `false`，最终走 `WindowAttributes::with_decorations(true)`。[`Titlebar` 契约][rune-titlebar] · [`Chrome` 字段][rune-chrome-options] · [平台分支与 insets][rune-sync-chrome] · [窗口属性][rune-window-attributes]

下面的 CSD 指客户端绘制装饰，SSD 指 compositor 绘制装饰。

| Linux 路径 | 当前源码如何决定外装饰 |
| --- | --- |
| **Wayland 通用** | Rune 开启 winit 的 `x11`、`wayland`、`wayland-dlopen`、`wayland-csd-adwaita-notitle`。winit 对普通装饰请求 `RequestServer`，对无装饰请求 `RequestClient` 并隐藏客户端 frame。SCTK `0.19.2` 在有 `zxdg_decoration_manager_v1` 时才发送偏好，初始模式是 `Client`；winit 收到 `Client` configure 时创建客户端 frame（需要 subcompositor），收到 `Server` 时丢弃它。`notitle` 是不绘制标题**文字**，不是取消标题栏、按钮或边框；单独去掉 Adwaita feature 也会落到 SCTK 的 `FallbackFrame`，不是无装饰模式。[Rune features][rune-winit-features] · [winit features][winit-features] · [标题文字][adwaita-title] · [建窗请求][winit-wayland-new] · [SCTK 模式][sctk-decoration] · [frame 类型][winit-csd-type] · [configure][winit-csd-configure] |
| **Fedora 45 Workstation / GNOME Wayland（当前会话）** | `rpm -q` 确认 Mutter 和 GNOME Shell 都是 `51.1-1.fc45.x86_64`。本轮只读枚举当前 Wayland registry（`wl_display.get_registry` + `sync`）：有 `xdg_wm_base`，没有名称含 `decoration` 的 globals，包括 `zxdg_decoration_manager_v1`。这与 [Mutter 51.1 的协议构建列表][mutter-protocols]、[Wayland 初始化][mutter-init] 一致。按前一行的分支，此时普通 Rune 窗口预期使用 Adwaita CSD，不是 Mutter 给原生 Wayland 窗口套的服务端标题栏。其 headerbar 名义高 35 pt，浮动窗可见边线 1 pt，外阴影和缩放命中区另算；最大化时隐藏外边框但仍画 headerbar，全屏时隐藏。圆角处 Rune 只按 winit 报告的半径清掉内容底部两角的外部像素，边线和阴影由 frame 的 subsurface 画。[尺寸常量][adwaita-dimensions] · [frame 绘制分支][adwaita-redraw] · [底边和侧边][adwaita-border] · [Rune 圆角处理][rune-corners] |
| **Fedora KDE / KWin Wayland** | 核对 Fedora 45 [KWin 包][fedora-kwin]对应的上游 `6.8.1`：KWin 发布 XDG decoration global，默认按客户端偏好处理（有装饰插件、未全屏且规则未覆盖时）。普通 winit 请求 `Server`，通常由 KWin 依照自己的装饰插件绘制；请求 `Client` 可以获得 CSD，但 KWin 的窗口装饰策略/规则可以覆盖。协议也明确客户端偏好并非命令，要服从 compositor 的 configure。仅修改 sctk-adwaita 样式不会改变 SSD 外框。[KWin global][kwin-global] · [默认策略][kwin-default] · [模式分支][kwin-mode] · [规则入口][kwin-rules] · [Wayland `set_mode`][xdg-decoration-mode] |
| **X11（Wayland 会话内则是 XWayland）** | winit 将装饰布尔值作为 `_MOTIF_WM_HINTS` 写给窗口管理器，无装饰请求不是“改成 Windows 外框”；装饰及样式由窗口管理器决定。例如 Mutter 的 X11 路径会读取该属性的装饰位。不是 sctk-adwaita，也没有 Win32 caption overlay。[winit X11 建窗与装饰][winit-x11-new] · [装饰属性][winit-x11-decoration] · [Motif 属性写入][winit-x11-motif] · [Mutter X11 处理][mutter-motif] |

Fedora 的限制是 **X11 桌面会话** 与 **XWayland 应用兼容** 分开：Fedora Workstation 43 起移除 GNOME X11 会话，但继续支持 X11 应用；Fedora KDE SIG 的 Plasma 6 变更自 Fedora 40 移除官方 X11 会话、仍支持 XWayland。这不意味着其他桌面环境或单独安装的会话都不可用。当前机器的 RPM 数据库也有 `xorg-x11-server-Xwayland`，未验证以该后端启动本应用。[Fedora GNOME 变更][fedora-gnome] · [Fedora KDE 变更][fedora-kde]

## 打包或启动能改变什么

- **能换 Linux 窗口后端，不能换成 Windows 的实现。** 当前 Rune 不调用 winit 的 `with_x11()`/`with_wayland()` 来固定后端。winit 优先选择非空的 `WAYLAND_DISPLAY` 或 `WAYLAND_SOCKET`；两者都为空或未设置时才靠非空 `DISPLAY` 选择 X11，选定的一侧连接失败也不会自动切换。若当前会话有可用的 `DISPLAY`，可以将 `env -u WAYLAND_DISPLAY -u WAYLAND_SOCKET opencode-rune` 留作以后获准时的一次 A/B 对照，不要写成 RPM 默认。`WINIT_UNIX_BACKEND` 在所用版本之前已经移除。[Rune 启动][rune-event-loop] · [winit 后端选择][winit-backend] · [winit 变更记录][winit-backend-history]
- **系统偏好能小幅改变现有 CSD，不等于换 frame。** 此版 winit 给 Adwaita frame 的是普通浅色、深色或自动预设。默认自动经 XDG Settings portal 读 `org.freedesktop.appearance/color-scheme`；另外读 `org.gnome.desktop.wm.preferences/button-layout`，可影响按钮的数量、顺序和左右位置（还受 compositor 报告的能力约束）。配色与边线仍是 sctk-adwaita 的 Rust 绘制，主窗口不是 GTK/Qt。`GTK_CSD`、`GTK_THEME`、`GDK_BACKEND`、`QT_QPA_PLATFORM` 不控制这条路径；不应在安装时改用户全局偏好。[winit frame config][winit-frame-config] · [portal 设置][adwaita-portal] · [按钮解析与能力][adwaita-buttons] · [预设配色][adwaita-theme]
- 核对了建窗属性、事件循环、部署入口及 Rune 参数解析，没有针对这个 Linux 外框的 RPM、CLI 或环境选择项。最容易误会的是 `--chrome`：它是 **headless** 抓图里标记 macOS traffic lights 的选项，不控制桌面窗口；当前 `WindowOptions::borderless` 是 Rust API 参数。RPM 可以携带源码补丁并重新编译，但那不是只换包壳或启动参数。[Rune CLI][rune-chrome-arg] · [headless 用途][rune-chrome-headless] · [WindowOptions API][rune-window-options]

## 为什么不能只去掉装饰

- **边缘拖拽缩放不同于拖动整窗。** Adwaita CSD 的标题栏和四条边各占一个 subsurface，边角命中产生 `FrameAction::Resize`，winit 用输入 serial 调用 xdg-shell `resize`。`set_hidden(true)` 会丢弃这些装饰部件；不会因为 `resizable` 仍为 `true` 就自动拥有同等缩放热区。winit 有 `drag_resize_window`，但当前 Rune 的主窗口没有调用它来补无装饰窗口的边角。Compositor 自己的快捷键不在这个结论内。[装饰部件][adwaita-parts] · [隐藏实现][adwaita-hide] · [命中动作][adwaita-pointer] · [winit 转发][winit-wayland-actions] · [winit `drag_resize_window`][winit-wayland-resize]
- **应用仍有整窗拖动路径。** 本仓库已有 [`drag-inset` 的 `.window_drag()`](../apps/desktop/src/shell/view/mod.rs#L295-L306) 和 `WindowTitlebar` 的空白命中；Rune 处理按下/触屏事件后会调 `winit::Window::drag_window()`，双击走最大化/恢复，不依赖 CSD。Wayland 的移动和缩放请求必须来自用户输入，winit 使用当前触点或指针的按钮 serial，Mutter 会检查其有效性；不是任意时刻可移动窗口。X11 则走 `_NET_WM_MOVERESIZE`。[Rune 事件][rune-titlebar-events] · [Rune 执行动作][rune-drag] · [winit serial][winit-wayland-serial] · [协议 `move`/`resize`][xdg-move-resize] · [Mutter 实现][mutter-move-resize] · [X11 请求][winit-x11-moveresize]
- **最小化会有实际回归。** Rune 在 `borderless: true` 时既滤掉 `Titlebar`，又让 `Host::minimize` 提前返回；本仓库已接的[应用菜单最小化动作](../apps/desktop/src/shell/menus/app_menu.rs#L280-L284) 会失效。`Tx::toggle_maximized()`、`Tx::close_window()` 有独立动作，后者保留 `on_close` 路径；仍需显示可操作的窗口按钮，不能指望 `Titlebar` 自动补齐。Adwaita 装饰原本可通过 `FrameAction::ShowMenu` 请求 Wayland 菜单，Rune 的自定义窗口菜单却只接 Win32；Linux 不会自动获得原来的右键菜单，更不会获得 Windows Snap Layouts。[创建时滤掉标题栏][rune-borderless-titlebar] · [最小化守卫][rune-minimize] · [窗口动作][rune-tx] · [Wayland frame 动作][winit-wayland-actions] · [Rune 菜单][rune-window-menu]

## 建议的改造范围

1. **先对着截图定范围。** 若是应用内容内那圈带圆角的面板，改应用主题/布局，不改窗口装饰。若只是 GNOME Wayland 浮动窗最外边的细线或阴影，优先在当前 rev 的 sctk-adwaita 绘制层改颜色、透明度或阴影强度，保留输入子表面和尺寸。不要先改 `VISIBLE_BORDER_SIZE` 或把窗口设成无装饰：边宽还参与圆角半径及阴影裁切。若要的只是独立标题栏按钮“长得更像 Windows”，同一画层也可以只改样式，仍保留独立标题栏及其行为。[边线/圆角几何][adwaita-border] · [frame 命中动作][adwaita-pointer]
2. **若要把窗口按钮并入标签/工具栏，做窗口平台 + shell 展示补丁。** 为普通 Linux 窗口显式选择客户端标题栏，而非复用 overlay 的 `borderless` 语义；在本仓库 `shell/view/chrome.rs` 和 `titlebar.rs` 为该模式保留标题行、按钮空间及已有拖拽区域。复用标准窗口动作，保证最小化仍走正常窗口路径，并保留/补上边角缩放。可借 [`caption.rs` 的视觉][rune-caption]，不能移植 Win32 hit-test；若还要支持 KDE，在收到 SSD configure 时降级为系统装饰，避免双栏。当前 winit 的 `has_client_side_frame()` 在 SSD、装饰关闭和 frame 创建失败时都为 `false`，不能拿它当“已确认无 SSD”的信号。[窗口模式约束][rune-window-options] · [winit frame 查询契约][winit-frame-query] · [协议 configure][xdg-decoration-configure]
3. **如果必须严格只改打包元数据，保留现状。** 可继续做 Fedora 包发布工作，或把 XWayland 留作诊断，但不能把它当成 Windows 式外框方案。

## 已选方向：普通主窗口的 Electron 式 frameless

目标是 [Electron 的 `frame: false`][electron-frameless]：取消单独的装饰栏，由应用把最小化、最大化/恢复、关闭画在自己的顶栏里。移动、贴靠、调整大小仍由 Wayland compositor 执行；“无框”不等于透明窗口、禁用所有阴影，或复制 Windows 专有的 Snap Layouts。Electron 同样将 [可拖动区域][electron-drag] 与按钮等交互区域分开。

1. **Rune：给正常窗口增加一个显式选择，而不是重定义 `borderless`。** 在 [正常窗口创建入口][rune-create] 把这一选择映射为 winit 的 `with_decorations(false)`，同时保留正常窗口语义，使现有最小化和关闭路径继续工作。关闭装饰和处理边角缩放放在同一窗口层：非最大化、非全屏的可缩放窗口在边角按下时调用 winit 的 `drag_resize_window`，由它使用当前输入 serial 请求 Wayland 调整大小。应用层的 [`on_created` 句柄][rune-handle] 提供 `with_raw_handle`，不暴露 winit 的 `Window`，也没有对应的关装饰和交互式缩放接口。
2. **OpenCode (Rune)：复用现有顶栏，只添加窗口控件。** 在 [`rune_app`](../apps/desktop/src/lib.rs#L209-L236) 接入该选择；用 [`chrome.rs`](../apps/desktop/src/shell/view/chrome.rs) 和 [`titlebar.rs`](../apps/desktop/src/shell/view/titlebar.rs) 维护标题行和三个按钮。空白区继续使用 `.window_drag()`，按钮和标签不参与拖动。窗口按钮复用 [现有最小化、最大化和关闭动作](../apps/desktop/src/shell/menus/app_menu.rs#L249-L283)，不另做窗口生命周期，也不改业务逻辑。
3. **先做一个默认关闭的 Fedora GNOME/Wayland 变体。** 不默认改变其它 Linux 构建或移除原来的装饰路径。先验收窗口上不再多一行，顶栏可拖动、按钮可用、四边和四角可调整大小，并检查顶部标签和侧边标签两种布局。若要进入上游常规发布，按仓库约定先在 Rune 落地窗口能力，再统一更新依赖 rev。

## 怎样接入 Fedora 打包

- **先验证窗口，再改打包。** 构建和封包放在 Podman，宿主不装开发工具。可沿用 [Ubuntu 24.04 的 CI 基线和构建依赖](../.github/workflows/opencode-rune-linux-build.yml#L59-L91)，使用 [`rust-toolchain.toml`](../rust-toolchain.toml) 固定的工具链和现有 `cargo build --locked -p opencode-desktop --profile release-quick`。换成 Fedora 构建镜像本身不会改变 Linux 窗口装饰。正式包保留 [浏览器引擎的构建时校验配置](releasing.md#L60-L64)，避免在只改窗口的同时改变浏览器功能。
- **用裸二进制在宿主对照，不必先安装 RPM。** 将两份二进制导出到宿主，分别设置 `RUNE_DIRS_ROOT` 到独立临时目录，并用 [`--fixture … --scene session`](../apps/desktop/README.md#L3-L6) 离线打开，避免碰日用 profile。人工检查拖动、边角缩放、双击、最小化/最大化/关闭、恢复、全屏及分数缩放；KDE 或 XWayland 只在纳入支持范围时额外验证。
- **样式确定后再隔离 Fedora 产物。** 如果只发布自己的 `.rpm`，可先复用 `package-linux.sh`，只分发 RPM；脚本仍会生成另外两种格式。[编译时嵌入的版本和渠道](../apps/desktop/src/surfaces/updater.rs#L252-L265)须与 [封包要求的环境变量](../apps/desktop/scripts/package-linux.sh#L4-L9) 一致。若要让同一流水线继续交付未改外观的 DEB 和 AppImage，则为 Fedora RPM 单独构建并传入启用新窗口样式的二进制，不要把它覆盖到三种格式共享的 staging 里。
- 若复用当前分支构建工作流，注意它的 [手动触发默认版本](../.github/workflows/opencode-rune-linux-build.yml#L68-L71) 为 `0.0.0-branch-N`，但 [版本写入脚本](../apps/desktop/scripts/set-crate-version.sh#L9-L16) 当前拒绝该格式（在临时目录确认 `0.0.0-branch-1` 被拒绝）。这是独立的打包问题，不是窗口问题。

**验证边界：** 本轮核对了固定版本源码、RPM 元数据、当前会话的 Wayland registry 以及上述版本脚本行为；没有编译、构建容器、安装工具或启动 OpenCode 窗口。未观察用户所指部位的截图，也未实测 KDE、XWayland 或补丁后的视觉/交互。当前 GNOME 的协议缺失已实测，具体原窗口外观是按固定源码推导。

[rune-rev]: https://github.com/anomalyco/rune/commit/4d8df909ffc633b09edcb3bfa43d5d386c191716
[official-window]: https://github.com/anomalyco/opencode/blob/f90047ff14/packages/desktop/src/main/windows/defaults.ts#L67-L82
[official-titlebar]: https://github.com/anomalyco/opencode/blob/f90047ff14/packages/app/src/shell/titlebar/titlebar.tsx#L68-L75
[electron-frameless]: https://www.electronjs.org/docs/latest/tutorial/custom-window-styles#frameless-windows
[electron-drag]: https://www.electronjs.org/docs/latest/tutorial/custom-window-interactions#custom-draggable-regions
[kit-titlebar]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/crates/rune-kit/src/shell/titlebar.rs#L112-L134
[rune-create]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/crates/rune/src/window/host/create.rs#L70-L95
[rune-handle]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/crates/rune/src/window/handle.rs#L221-L232
[rune-win32]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/crates/rune/src/platform/win32/frame.rs#L1-L26
[rune-win32-hit]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/crates/rune/src/platform/win32/frame.rs#L568-L594
[rune-caption]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/crates/rune/src/window/titlebar/caption.rs#L23-L102
[rune-titlebar]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/crates/rune/src/window/titlebar.rs#L16-L65
[rune-chrome-options]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/crates/rune/src/tooling.rs#L63-L81
[rune-sync-chrome]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/crates/rune/src/window/chrome.rs#L31-L112
[rune-window-options]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/crates/rune/src/window/spec.rs#L105-L145
[rune-window-attributes]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/crates/rune/src/window/spec.rs#L198-L212
[rune-winit-features]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/crates/rune/Cargo.toml#L103-L106
[winit-features]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/winit/Cargo.toml#L99-L122
[winit-wayland-new]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/winit/src/platform_impl/linux/wayland/window/mod.rs#L99-L125
[sctk-decoration]: https://github.com/Smithay/client-toolkit/blob/c583de8dd5651f8168c6513cd282137c42aae049/src/shell/xdg/mod.rs#L95-L151
[winit-csd-type]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/winit/src/platform_impl/linux/wayland/window/state.rs#L47-L50
[winit-csd-configure]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/winit/src/platform_impl/linux/wayland/window/state.rs#L304-L334
[adwaita-title]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/sctk-adwaita/src/title.rs#L27-L44
[mutter-protocols]: https://github.com/GNOME/mutter/blob/9134e3a5869ce232bf95b77519005865747ba603/src/meson.build#L1008-L1058
[mutter-init]: https://github.com/GNOME/mutter/blob/9134e3a5869ce232bf95b77519005865747ba603/src/wayland/meta-wayland.c#L992-L1028
[adwaita-dimensions]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/sctk-adwaita/src/theme.rs#L4-L11
[adwaita-redraw]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/sctk-adwaita/src/lib.rs#L213-L244
[adwaita-border]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/sctk-adwaita/src/lib.rs#L765-L855
[rune-corners]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/crates/rune/src/window/surface/corners.rs#L1-L56
[fedora-kwin]: https://packages.fedoraproject.org/pkgs/kwin/kwin/fedora-45.html
[kwin-global]: https://github.com/KDE/kwin/blob/1b798c05c19b1124edb1e16623191fcd2c128fd0/src/wayland_server.cpp#L350-L355
[kwin-default]: https://github.com/KDE/kwin/blob/1b798c05c19b1124edb1e16623191fcd2c128fd0/src/xdgshellwindow.h#L262
[kwin-mode]: https://github.com/KDE/kwin/blob/1b798c05c19b1124edb1e16623191fcd2c128fd0/src/xdgshellwindow.cpp#L1400-L1484
[kwin-rules]: https://github.com/KDE/kwin/blob/1b798c05c19b1124edb1e16623191fcd2c128fd0/src/xdgshellwindow.cpp#L519-L534
[xdg-decoration-mode]: https://gitlab.freedesktop.org/wayland/wayland-protocols/-/blob/1.48/unstable/xdg-decoration/xdg-decoration-unstable-v1.xml#L117-139
[xdg-decoration-configure]: https://gitlab.freedesktop.org/wayland/wayland-protocols/-/blob/1.48/unstable/xdg-decoration/xdg-decoration-unstable-v1.xml#L163-173
[winit-x11-new]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/winit/src/platform_impl/linux/x11/window.rs#L355-L362
[winit-x11-decoration]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/winit/src/platform_impl/linux/x11/window.rs#L1037-L1052
[winit-x11-motif]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/winit/src/platform_impl/linux/x11/util/hint.rs#L145-L167
[mutter-motif]: https://github.com/GNOME/mutter/blob/9134e3a5869ce232bf95b77519005865747ba603/src/x11/window-props.c#L859-L900
[fedora-gnome]: https://fedoraproject.org/wiki/Changes/WaylandOnlyGNOME#Release_Notes
[fedora-kde]: https://fedoraproject.org/wiki/Changes/KDE_Plasma_6#Release_Notes
[rune-event-loop]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/crates/rune/src/window/event_loop.rs#L132-L162
[winit-backend]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/winit/src/platform_impl/linux/mod.rs#L734-L775
[winit-backend-history]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/winit/src/changelog/v0.29.md#L134
[winit-frame-config]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/winit/src/platform_impl/linux/wayland/window/state.rs#L1280-L1286
[adwaita-portal]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/sctk-adwaita/src/config.rs#L61-L109
[adwaita-buttons]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/sctk-adwaita/src/buttons.rs#L85-L197
[adwaita-theme]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/sctk-adwaita/src/theme.rs#L20-L73
[rune-chrome-arg]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/crates/rune/src/tooling/args.rs#L390-L395
[rune-chrome-headless]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/crates/rune/src/tooling/headless/frame.rs#L249-L256
[adwaita-parts]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/sctk-adwaita/src/parts.rs#L53-L139
[adwaita-hide]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/sctk-adwaita/src/lib.rs#L392-L406
[adwaita-pointer]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/sctk-adwaita/src/pointer.rs#L29-L101
[winit-wayland-actions]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/winit/src/platform_impl/linux/wayland/window/state.rs#L483-L545
[winit-wayland-resize]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/winit/src/platform_impl/linux/wayland/window/state.rs#L461-L479
[rune-titlebar-events]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/crates/rune/src/window/host/events.rs#L554-L585
[rune-drag]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/crates/rune/src/window/surface/win.rs#L503-L521
[winit-wayland-serial]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/winit/src/platform_impl/linux/wayland/window/state.rs#L251-L261
[xdg-move-resize]: https://gitlab.freedesktop.org/wayland/wayland-protocols/-/blob/1.48/stable/xdg-shell/xdg-shell.xml#L753-827
[mutter-move-resize]: https://github.com/GNOME/mutter/blob/9134e3a5869ce232bf95b77519005865747ba603/src/wayland/meta-wayland-xdg-shell.c#L323-L396
[winit-x11-moveresize]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/winit/src/platform_impl/linux/x11/window.rs#L1660-L1717
[rune-borderless-titlebar]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/crates/rune/src/window/host.rs#L344
[rune-minimize]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/crates/rune/src/window/host/shell_requests.rs#L11-L27
[rune-tx]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/crates/rune/src/el/tx.rs#L410-L443
[rune-window-menu]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/crates/rune/src/window/chrome.rs#L173-L192
[winit-frame-query]: https://github.com/anomalyco/rune/blob/4d8df909ffc633b09edcb3bfa43d5d386c191716/vendor/winit/src/platform/wayland.rs#L92-L111
