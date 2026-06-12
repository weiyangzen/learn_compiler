# Research: sources/linux/drivers/gpu/drm/vgem/Kconfig

## Purpose
Defines the build configuration option for the virtual GEM provider driver.

## Important APIs/Data Structures
`DRM_VGEM` is a tristate option named "Virtual GEM provider". It depends on DRM and MMU and selects `DRM_GEM_SHMEM_HELPER`.

## Control Flow
Kconfig enables VGEM only when memory management and DRM infrastructure are present. If selected as a module, the help text states the module is named `vgem`.

## Dependencies
Requires DRM core, MMU support, and shmem GEM helpers used by `vgem_drv.c`.

## Integration Points
The symbol controls `obj-$(CONFIG_DRM_VGEM)` in the VGEM Makefile and exposes a render-only virtual GEM device for users such as software renderers and display servers.

## Risks
Because VGEM is virtual and widely used for dma-buf sharing tests, disabling it can affect userspace test coverage. Missing shmem helper selection would break the object implementation.

## Test/Build Signals
Build signals are Kconfig visibility and successful build of `vgem.o`/`vgem.ko`. Runtime signals include creation of a render node and successful dumb/shmem GEM allocation.
