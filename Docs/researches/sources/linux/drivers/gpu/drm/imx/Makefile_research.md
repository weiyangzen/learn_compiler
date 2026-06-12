# Research: sources/linux/drivers/gpu/drm/imx/Makefile

## Purpose
This Makefile routes selected i.MX DRM configuration symbols to the corresponding driver subdirectories.

## Important APIs/Data Structures
- `obj-$(CONFIG_DRM_IMX8_DC) += dc/`
- `obj-$(CONFIG_DRM_IMX_DCSS) += dcss/`
- `obj-$(CONFIG_DRM_IMX) += ipuv3/`
- `obj-$(CONFIG_DRM_IMX_LCDC) += lcdc/`

## Control Flow
The kernel build system expands enabled `obj-*` entries and descends into selected subdirectories.

## Dependencies
- Depends on Kconfig symbols defined by the i.MX DRM Kconfig hierarchy.
- Requires each referenced subdirectory to provide its own Makefile.

## Integration Points
- Connects the top-level DRM GPU build to i.MX DC, DCSS, IPUv3, and LCDC driver objects.
- Mirrors the options sourced by `sources/linux/drivers/gpu/drm/imx/Kconfig`.

## Risks
- Symbol or directory mismatches result in drivers silently not building or build errors.
- This file does not encode dependencies; it trusts Kconfig selection.

## Test/Build Signals
- Kernel builds with each config symbol enabled verify subdirectory traversal.
- Missing subdirectory Makefiles fail during kbuild.
