# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_dsi.c

## Purpose
This file is Exynos-specific glue around the shared Samsung DSIM MIPI DSI bridge/host driver. It connects DSIM to the Exynos component framework, creates a DRM encoder, registers the MIPI DSI host, handles panel attach/detach, and forwards TE interrupts to the Exynos CRTC.

## Important APIs/data structures
- `struct exynos_dsi` contains the DRM encoder stored in `dsim->priv`.
- `exynos_dsi_exynos_host_ops` provides register/unregister, attach/detach, and TE IRQ callbacks to `samsung-dsim`.
- Per-SoC `samsung_dsim_plat_data` instances select DSIM hardware type for compatible strings.
- `dsi_driver` delegates probe/remove and PM to the shared Samsung DSIM implementation.

## Control flow
The shared DSIM probe calls Exynos host registration, which allocates `struct exynos_dsi`, stores it in `dsim->priv`, marks bridge pre-enable order, and adds a component. Component bind initializes a simple encoder, maps it to the LCD CRTC, and registers the MIPI host. When a DSI device attaches, the code attaches the DSIM bridge to the encoder, records lanes/format/mode flags, updates the LCD CRTC `i80_mode` flag for command mode, and emits a hotplug event if polling is active. TE IRQs call `exynos_drm_crtc_te_handler()` when video output is available.

## Dependencies
The file depends on component framework, OF matching, platform devices, `drm/bridge/samsung-dsim.h`, DRM probe helpers, simple KMS helpers, and local CRTC/driver headers.

## Integration points
FIMD command-mode behavior depends on `i80_mode` set here. MIC bridge mode-setting reads the CRTC command-mode flag. The master driver lists `dsi_driver` as a component driver, and the DSI host registers panel or bridge endpoints through the MIPI DSI framework.

## Risks
`exynos_dsi_host_attach()` calls `drm_bridge_attach()` without checking its return value, so bridge attachment failures may be missed. The call to `exynos_drm_crtc_get_by_type()` is assumed to succeed. Unbind directly calls the DSIM bridge atomic disable callback, which assumes bridge funcs are initialized and the bridge is in a compatible state.

## Test/build signals
Build coverage comes from `CONFIG_DRM_EXYNOS_DSI` and the shared Samsung DSIM driver. Runtime signals include successful DSI host registration, panel attach hotplug events, correct command/video mode selection, and TE-triggered updates for command-mode panels.
