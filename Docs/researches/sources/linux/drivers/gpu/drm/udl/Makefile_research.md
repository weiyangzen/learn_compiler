# Research: sources/linux/drivers/gpu/drm/udl/Makefile

## Purpose
Defines the object list for the DisplayLink UDL DRM driver.

## Important APIs and Data Structures
`udl-y` includes `udl_drv.o`, `udl_modeset.o`, `udl_main.o`, `udl_transfer.o`, and `udl_edid.o`. `obj-$(CONFIG_DRM_UDL) := udl.o` links them under the UDL config symbol.

## Control Flow
Kbuild compiles each listed C file and links the aggregate `udl.o` when `CONFIG_DRM_UDL` is enabled.

## Dependencies
Depends on `CONFIG_DRM_UDL` and the C files named in `udl-y`.

## Integration Points
Ties USB registration, URB management, modesetting, EDID, and transfer compression into one driver object.

## Risks
Object-list drift can produce missing symbols across the tightly coupled UDL files.

## Test and Build Signals
A successful kernel build of `udl.o` is the direct signal; unresolved symbol errors indicate Makefile or prototype mismatch.
