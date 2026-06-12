# Research: sources/linux/drivers/gpu/drm/tilcdc/Makefile

## Purpose
Defines build composition for the tilcdc DRM driver and optional legacy panel compatibility helper.

## Important APIs/Data Structures
`tilcdc-y` lists `tilcdc_plane.o`, `tilcdc_crtc.o`, `tilcdc_encoder.o`, and `tilcdc_drv.o` as the main driver objects. `obj-$(CONFIG_DRM_TILCDC)` builds `tilcdc.o`. `obj-$(CONFIG_DRM_TILCDC_PANEL_LEGACY)` builds both `tilcdc_panel_legacy.o` and `tilcdc_panel_legacy.dtbo.o`.

## Control Flow
No runtime flow exists. Build flow conditionally adds objects based on Kconfig symbols and adds `-Werror` unless `KCFLAGS` already contains `-W`.

## Dependencies
Depends on Kbuild variables and the Kconfig symbols declared in this directory.

## Integration Points
Connects source files to the kernel build. The dtbo object is required by `tilcdc_panel_legacy.c` external symbols.

## Risks
`-Werror` can turn warning-only changes into build failures. Legacy helper requires the generated dtbo symbols to be present.

## Test/Build Signals
Successful `CONFIG_DRM_TILCDC` builds should produce the combined tilcdc object; enabling legacy support should also produce the overlay object.
