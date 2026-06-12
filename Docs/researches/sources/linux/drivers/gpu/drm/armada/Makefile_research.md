# Research: sources/linux/drivers/gpu/drm/armada/Makefile

## Purpose
Defines the object list for the Armada DRM driver and conditionally includes debugfs and fbdev support.

## Important APIs/Data Structures
- `armada-y` includes CRTC, driver, framebuffer, GEM, overlay, plane, trace, and Armada 510 variant objects.
- `armada-$(CONFIG_DEBUG_FS)` adds `armada_debugfs.o`.
- `armada-$(CONFIG_DRM_FBDEV_EMULATION)` adds `armada_fbdev.o`.
- `obj-$(CONFIG_DRM_ARMADA) := armada.o` builds the composite module/built-in object.

## Control Flow
There is no runtime flow. Kbuild expands the object list according to configuration and links it into `armada.o`.

## Dependencies
- Driven by `DRM_ARMADA` from `Kconfig`.
- Conditional objects must match `#ifdef` uses in source files and declarations in headers.

## Integration Points
- Ensures `armada_510.o` is always part of the driver because the listed supported hardware is Armada 510/Dove.
- Links optional `armada_fbdev.o` only when the DRM fbdev emulation path needs it.

## Risks
- Removing an object from `armada-y` can leave unresolved symbols such as plane, overlay, or variant hooks.
- Optional object conditions must match preprocessor guards in headers and users.

## Test/Build Signals
- Build outputs a single `armada.o` target when `CONFIG_DRM_ARMADA` is enabled.
- Debugfs and fbdev symbol availability should change with their respective config options.
