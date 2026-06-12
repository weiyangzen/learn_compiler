# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/Makefile

## Purpose
`rcar-du/Makefile` defines the R-Car DU DRM module composition and optional companion objects. It maps Kconfig symbols to the core DU object list and optional CMM/VSP/writeback/encoder objects.

## Important APIs/Data Structures
- `rcar-du-drm-y` always includes `rcar_du_crtc.o`, `rcar_du_drv.o`, `rcar_du_encoder.o`, `rcar_du_group.o`, `rcar_du_kms.o`, and `rcar_du_plane.o`.
- `rcar-du-drm-$(CONFIG_DRM_RCAR_VSP)` adds `rcar_du_vsp.o`.
- `rcar-du-drm-$(CONFIG_DRM_RCAR_WRITEBACK)` adds `rcar_du_writeback.o`.
- Top-level objects include `rcar_cmm.o`, `rcar-du-drm.o`, `rcar_dw_hdmi.o`, `rcar_lvds.o`, and `rcar_mipi_dsi.o` based on their Kconfig symbols.

## Control Flow
- Kbuild combines the `rcar-du-drm-*` objects into the main DU driver object when `CONFIG_DRM_RCAR_DU` is enabled.
- Optional object inclusion follows the configuration generated from `Kconfig`.

## Dependencies
- Depends on Kbuild composite-object syntax and Kconfig symbols from `rcar-du/Kconfig`.
- Source files listed here rely on headers and companion objects in the same directory.

## Integration Points
- Binds the reports for CRTC, driver, encoder, group, KMS, and plane files into one driver module.
- Connects optional CMM and encoder modules to their separate platform drivers.

## Risks
- Core object order is generally not semantic, but missing any core object would break link-time symbol resolution.
- Optional symbols must remain aligned with both Kconfig and code-level `#ifdef`/stub behavior.

## Test/Build Signals
- Kernel builds with different R-Car DU feature combinations validate object selection.
- Link errors would expose missing optional dependency handling or stale object names.
