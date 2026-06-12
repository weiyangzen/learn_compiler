# Research: sources/linux/drivers/gpu/drm/vgem/Makefile

## Purpose
Builds the VGEM DRM module from driver and fence implementation objects.

## Important APIs/Data Structures
Defines `vgem-y := vgem_drv.o vgem_fence.o` and links it when `CONFIG_DRM_VGEM` is enabled.

## Control Flow
Kbuild compiles the two object files into the VGEM module or built-in object according to Kconfig.

## Dependencies
Depends on `vgem_drv.c` providing module/device registration and `vgem_fence.c` providing ioctl implementations referenced by the driver table.

## Integration Points
Connects the Kconfig symbol to the VGEM source files and ensures fence ioctls are linked with the GEM provider.

## Risks
Dropping `vgem_fence.o` would leave ioctl symbols unresolved. Adding new VGEM functionality requires updating this object list.

## Test/Build Signals
Successful `CONFIG_DRM_VGEM=m/y` build and module load are the main signals.
