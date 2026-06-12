# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/core.c

## Purpose
This file is the top-level module and platform-driver coordinator for the OMAP fbdev DSS stack. It stores the core platform device, exposes board-data helpers, initializes DSS features and debugfs, registers PM notifications, orders platform driver registration for output blocks, and disables displays during shutdown.

## Important APIs/Data Structures
- `core` stores the core `platform_device` and default display name.
- Module parameter `def_disp` provides a user-selected default display name.
- Exported helpers include `omapdss_get_default_display_name()`, `omapdss_get_version()`, `dss_get_core_pdev()`, `dss_dsi_enable_pads()`, `dss_dsi_disable_pads()`, and `dss_set_min_bus_tput()`.
- Debugfs support creates `<debugfs>/omapdss/clk` and allows other DSS files to add seq-file debug entries through `dss_debugfs_create_file()`.
- `dss_output_drv_reg_funcs[]` and `dss_output_drv_unreg_funcs[]` encode platform-driver registration and teardown order for DSS, DISPC, DSI, DPI, SDI, VENC, HDMI4, and HDMI5.

## Control Flow
`omap_dss_init()` first probes the core platform driver with `platform_driver_probe()`. The probe stores `core.pdev`, initializes feature data based on `omapdss_get_version()`, initializes debugfs, applies `def_disp` if provided, and registers a PM notifier. After core probe succeeds, `omap_dss_init()` walks the registration function array to register each enabled output/platform driver.

PM notifications call `dss_suspend_all_devices()` before suspend/hibernation/restore and `dss_resume_all_devices()` afterward. Shutdown calls `dss_disable_all_devices()` to turn off active displays. Exit reverses output driver registration using the unregistration array and unregisters the core platform driver.

## Dependencies
- Linux platform driver, PM notifier, debugfs, seq-file, regulator, device, and module APIs.
- Board/platform data through `struct omap_dss_board_info`.
- Internal feature initialization from `dss_features_init()` and display lifecycle helpers from `display.c`.
- Compile-time output selections from DSS Kconfig.

## Integration Points
- Provides the core platform device pointer consumed by compatibility initialization and other DSS internals.
- Delegates DSI pad and bus throughput operations to board-provided callbacks.
- Acts as the module initialization root for all DSS output drivers included by Kconfig.
- Offers debugfs registration for DISPC, DSS clocks, and optional IRQ statistics.

## Risks
- `omapdss_get_version()` dereferences `core.pdev->dev.platform_data`; missing or malformed platform data will fail hard.
- Registration error unwind uses array-index arithmetic that must stay aligned with the registration and unregistration arrays.
- The PM notifier disables/enables all registered displays broadly; individual panel drivers must handle repeated transitions and partial failures.
- Debugfs creation is optional and silent when disabled, so diagnostics depend on build configuration.

## Test and Build Signals
- Build should be checked for configurations with each output option enabled/disabled because the registration arrays are conditional.
- Runtime success appears as successful `omapdss` platform probe, feature initialization, debugfs directory creation when enabled, and successful registration of each output platform driver.
- PM and shutdown testing should verify active displays are disabled before suspend/shutdown and restored after resume when `activate_after_resume` was set.
