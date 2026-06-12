# Research: sources/linux/drivers/gpu/drm/etnaviv/Makefile

## Purpose
This file defines the object composition for the Etnaviv DRM driver module or built-in object.

## Important APIs/Data Structures
The key Kbuild variable is `etnaviv-y`, listing objects for buffer management, command validation, command-buffer suballocation, DRM entry points, dumps, GEM, submit, GPU, hardware database, IOMMU v1/v2, MMU, perfmon, flop reset, and scheduler support. `obj-$(CONFIG_DRM_ETNAVIV) += etnaviv.o` ties this aggregate to the Kconfig symbol.

## Control Flow
There is no runtime control flow. Kbuild compiles the listed `.o` files and links them into `etnaviv.o` when `CONFIG_DRM_ETNAVIV` is enabled.

## Dependencies
This file depends on Kbuild conventions and the `CONFIG_DRM_ETNAVIV` symbol. The object list assumes the corresponding source files and headers are present in the same directory.

## Integration Points
The Makefile is the bridge between the Kconfig selection and the Etnaviv source implementation. It ensures cross-file APIs declared in `etnaviv_drv.h`, `etnaviv_gem.h`, and other local headers are linked into one driver image.

## Risks
Omitting an object from `etnaviv-y` can produce unresolved symbols or silently remove runtime features. Adding source files without updating this list leaves code unbuilt. Ordering is normally not semantically important, but missing core objects such as `etnaviv_sched.o`, `etnaviv_gpu.o`, or `etnaviv_gem_submit.o` breaks driver operation.

## Test/Build Signals
The primary signal is successful kernel/module link of `etnaviv.o`. Symbol resolution for functions referenced from the listed subset, such as `etnaviv_gpu_driver`, `etnaviv_ioctl_gem_submit`, and IOMMU helpers, confirms the aggregate includes the necessary implementation units.
