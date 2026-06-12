# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/Kconfig

## Purpose
`rcar-du/Kconfig` defines configuration symbols for the Renesas R-Car Display Unit DRM driver and related internal encoders/compositor support: CMM, DW HDMI, LVDS, MIPI DSI, VSP compositor, and writeback.

## Important APIs/Data Structures
- `DRM_RCAR_DU` is the main tristate driver symbol and selects DRM helpers, bridge connector support, GEM DMA helpers, and videomode helpers.
- `DRM_RCAR_USE_CMM` gates user-visible CMM support; `DRM_RCAR_CMM` is the actual tristate object symbol.
- `DRM_RCAR_DW_HDMI`, `DRM_RCAR_USE_LVDS`/`DRM_RCAR_LVDS`, and `DRM_RCAR_USE_MIPI_DSI`/`DRM_RCAR_MIPI_DSI` configure output encoder support.
- `DRM_RCAR_VSP` enables VSP compositor integration when VSP1 dependency constraints are met.
- `DRM_RCAR_WRITEBACK` defaults on for ARM64 and depends on the DU driver.

## Control Flow
- Kconfig dependency resolution determines which object files are built by `rcar-du/Makefile`.
- Helper symbols with `default DRM_RCAR_DU` make optional support follow the main driver unless explicitly disabled.

## Dependencies
- Depends on DRM, OF, ARM/ARM64 or compile-test, and Renesas architecture or compile-test for the main DU driver.
- Encoder subfeatures depend on relevant DRM bridge, panel, MIPI DSI, reset-controller, and PM support.
- VSP support depends on `VIDEO_RENESAS_VSP1` being built in or module-compatible with `DRM_RCAR_DU`.

## Integration Points
- Controls inclusion of all R-Car DU source files in this work item through Kbuild.
- Enables optional integration points used by the C files: CMM APIs, LVDS/DSI bridge hooks, VSP planes, and writeback connectors.

## Risks
- Dependency mismatches can produce link failures, especially for VSP built-in/module combinations.
- Defaults may enable optional blocks on platforms where DT or hardware support is incomplete, making probe deferral or runtime fallback important.

## Test/Build Signals
- `COMPILE_TEST` builds are important because many symbols are available outside Renesas platforms.
- Matrix builds should cover `DRM_RCAR_DU=y/m`, with and without CMM, VSP, LVDS, DSI, HDMI, and writeback.
