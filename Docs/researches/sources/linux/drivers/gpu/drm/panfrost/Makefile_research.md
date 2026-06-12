# Research: sources/linux/drivers/gpu/drm/panfrost/Makefile

## Purpose
This file declares how the Panfrost DRM driver is linked. It lists the object files that compose `panfrost.o` and ties that composite object to `CONFIG_DRM_PANFROST`.

## Important APIs/Data Structures
The key build variables are `panfrost-y` and `obj-$(CONFIG_DRM_PANFROST)`. `panfrost-y` contains the driver implementation units: core driver, device lifecycle, devfreq, GEM, shrinker, GPU, job manager, MMU, performance counters, and core dump support.

## Control Flow
When `CONFIG_DRM_PANFROST` is enabled, Kbuild links all objects listed in `panfrost-y` into the composite `panfrost.o`. That object is then built into the kernel or as a module depending on whether the Kconfig symbol is `y` or `m`.

## Dependencies
The Makefile depends on `Kconfig` exposing `CONFIG_DRM_PANFROST` and on all listed `.c` files compiling with the headers and selected subsystems. It includes `panfrost_perfcnt.o`, which is part of the driver but outside this work-item source list.

## Integration Points
It integrates the Panfrost directory with the top-level kernel build. The object list establishes link-time availability of APIs used across files, such as `panfrost_device_init()`, `panfrost_jm_init()`, `panfrost_mmu_map()`, and `panfrost_core_dump()`.

## Risks
Missing an object here can produce undefined references or silently omit runtime functionality. Adding an object without the required Kconfig selects can break builds. Because the file always includes devfreq, shrinker, perfcnt, and dump objects when Panfrost is enabled, conditional code must be handled in C preprocessor guards or dependencies rather than by this Makefile.

## Test/Build Signals
The primary signal is that `CONFIG_DRM_PANFROST=m` produces one `panfrost.ko` containing all listed objects and no unresolved symbols. `CONFIG_DRM_PANFROST=y` should link into vmlinux. Incremental builds should rebuild the composite object when any listed object changes.
