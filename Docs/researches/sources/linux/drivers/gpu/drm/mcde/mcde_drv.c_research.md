# Research: sources/linux/drivers/gpu/drm/mcde/mcde_drv.c

## Purpose
This file is the top-level ST-Ericsson MCDE DRM platform driver. It allocates the DRM device, powers and probes the MCDE hardware, registers DSI component drivers, binds the DRM/KMS device, creates modeset resources, and handles module registration/removal/shutdown.

## Important APIs and Data Structures
Key objects are `mcde_drm_driver`, `mcde_mode_config_funcs`, `mcde_mode_config_helpers`, component master ops, `mcde_driver`, and the module init/exit functions. `mcde_probe()` is the main platform probe path; `mcde_drm_bind()` and `mcde_drm_unbind()` are component master callbacks.

## Control Flow
Probe allocates `struct mcde`, enables EPOD and VANA regulators, enables the MCDE clock, obtains LCD/HDMI clocks, maps registers, requests IRQ, validates the hardware PID against U8500v2, clears interrupts, populates child devices, builds a component match for DSI subdrivers, power-cycles EPOD for reset, and adds the component master. Bind initializes DRM mode config, binds all components, calls `mcde_modeset_init()`, registers the DRM device, and starts client setup. Modeset init resolves a DSI bridge or direct DPI panel/bridge, sets mode limits, initializes vblank and display pipe, attaches the bridge, resets mode config, and enables polling.

## Dependencies
The driver depends on platform devices, device tree, component framework, regulators, clocks, IRQs, DRM managed allocation, DMA GEM/fbdev helpers, bridge/panel helpers, vblank, and the local display/DSI APIs.

## Integration Points
This is the module entry for the MCDE folder. It registers `mcde_dsi_driver` before the MCDE master driver, receives MCDE IRQs and delegates display IRQ handling, and calls into `mcde_display_init()` after component binding. Direct DPI fallback uses `drm_of_find_panel_or_bridge()` if DSI did not provide a bridge.

## Risks
The probe rejects all hardware revisions except PID `0x03000800`. Error paths must balance enabled regulators and clocks, with special handling after EPOD is intentionally disabled for reset. Component matching requires at least one DSI child driver; systems using only direct DPI still need matching logic to reach modeset fallback.

## Test and Build Signals
Build signals are `CONFIG_DRM_MCDE` module or built-in compilation. Runtime signals include PID log output, successful child DSI population, component bind completion, DRM device registration, visible DSI or DPI output, and clean shutdown through `drm_atomic_helper_shutdown()`.
