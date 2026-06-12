# Research: sources/linux/drivers/gpu/drm/panthor/Makefile

## Purpose
Defines the object composition for the Panthor DRM driver and wires it to `CONFIG_DRM_PANTHOR`.

## Important APIs and Data Structures
The `panthor-y` aggregate includes devfreq, device, driver, firmware, GEM, GPU, heap, hardware abstraction, MMU, power, and scheduler objects. `obj-$(CONFIG_DRM_PANTHOR) += panthor.o` builds the aggregate. `CFLAGS_panthor_gpu.o := -I$(src)` adds the local source directory include path for the GPU object.

## Control Flow
Kbuild expands `panthor-y` into the linked `panthor.o` module or builtin object when the Kconfig symbol is enabled. The object order establishes link participation but not runtime initialization order; runtime sequencing is handled in `panthor_device_init()` and module init.

## Dependencies
Depends on all listed `.c` files existing and on Kconfig-selected DRM, IOMMU, scheduler, and devfreq infrastructure. The local include flag supports generated or local includes used by `panthor_gpu.c`, notably trace header inclusion.

## Integration Points
Works with `Kconfig` to compile Panthor as a DRM platform driver. The aggregate contains files outside this work item, including MMU, power, and scheduler modules that are called by the researched files.

## Risks
Removing an object from `panthor-y` can lead to unresolved symbols because the researched files are tightly coupled. Adding new modules requires updating this list, otherwise code may compile locally in isolation but fail in kernel builds.

## Test and Build Signals
Build signal is successful generation of `panthor.o` under `CONFIG_DRM_PANTHOR`. Link errors identify missing object membership or missing selected Kconfig dependencies.
