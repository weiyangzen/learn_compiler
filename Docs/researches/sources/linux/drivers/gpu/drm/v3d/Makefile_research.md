# Research: sources/linux/drivers/gpu/drm/v3d/Makefile

## Purpose
Defines the Broadcom V3D DRM driver object composition.

## Important APIs and Data Structures
`v3d-y` lists core objects including BO, debugfs, driver, fence, GEM/reset/cache, IRQ, MMU, performance monitor, scheduler, submit, trace, and sysfs components. `obj-$(CONFIG_DRM_V3D) += v3d.o` links them when enabled.

## Control Flow
Kbuild compiles each listed object and links them into `v3d.o` according to `CONFIG_DRM_V3D`.

## Dependencies
Depends on `CONFIG_DRM_V3D` and the source files named in `v3d-y`; some named objects are outside this work item but part of the build target.

## Integration Points
Connects the files in this subset with scheduler, submit, trace, and sysfs components referenced by prototypes in `v3d_drv.h`.

## Risks
Because the object list includes files beyond this subset, research limited to this list cannot fully validate all symbol providers. Object-list drift would surface as link failures.

## Test and Build Signals
The key signal is a successful kernel build of `v3d.o` with all listed objects linked and no unresolved symbols.
