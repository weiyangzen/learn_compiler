# Research: sources/linux/drivers/gpu/drm/sprd/Makefile

## Purpose
Defines the composite object list for the Unisoc DRM driver.

## Important APIs/data structures
Uses `sprd-drm-y` to aggregate `sprd_drm.o`, `sprd_dpu.o`, `sprd_dsi.o`, and `megacores_pll.o`, then maps `CONFIG_DRM_SPRD` to `sprd-drm.o`.

## Control flow
Kbuild links the four implementation objects into one module/built-in object when `DRM_SPRD` is enabled.

## Dependencies
Depends on the adjacent Kconfig symbol and kernel Kbuild composite-object rules.

## Integration points
The aggregation allows `sprd_drm.c` to register master, DPU, and DSI platform drivers as one module.

## Risks
All components are built together, so compile errors in DSI or PLL code break the whole driver even for configurations that only exercise the DPU path.

## Test/build signals
Successful build of `sprd-drm.o` confirms all component objects and cross-object symbols link.
