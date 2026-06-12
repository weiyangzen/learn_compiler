# Research: sources/linux/drivers/gpu/drm/arm/Makefile

## Purpose
This Makefile maps ARM DRM Kconfig symbols to built objects. It builds HDLCD, Mali-DP, and descends into the Komeda display directory when `CONFIG_DRM_KOMEDA` is enabled.

## Important APIs/data structures
Important targets are `hdlcd-y`, `mali-dp-y`, `obj-$(CONFIG_DRM_HDLCD)`, `obj-$(CONFIG_DRM_MALI_DISPLAY)`, and `obj-$(CONFIG_DRM_KOMEDA)`. The target names determine resulting modules: `hdlcd`, `mali-dp`, and the nested display build.

## Control flow
The kernel build system expands each `obj-$(CONFIG_...)` entry based on Kconfig state. For Komeda, it enters `display/`, whose `Kbuild` then enters `komeda/`.

## Dependencies
Dependencies are declared in Kconfig rather than this Makefile. The file assumes the listed object files implement the linked driver units.

## Integration points
This is the build bridge between `drivers/gpu/drm/arm/Kconfig` and the C sources. It also groups Mali-DP objects into one composite object.

## Risks
Adding or removing source files without updating this Makefile can create unresolved symbols or dead code. The `display/` recursion is conditional on `DRM_KOMEDA`, so misplaced Komeda objects would not build.

## Test/build signals
Signals are successful module builds for `hdlcd.o`, `mali-dp.o`, and Komeda via `display/`; `make M=drivers/gpu/drm/arm` should exercise the target wiring.
