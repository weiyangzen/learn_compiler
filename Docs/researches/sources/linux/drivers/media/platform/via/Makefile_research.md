# Research: sources/linux/drivers/media/platform/via/Makefile

## Purpose
This Makefile connects the VIA camera Kconfig option to the compiled object.

## Important APIs/Data Structures
- `obj-$(CONFIG_VIDEO_VIA_CAMERA) += via-camera.o` is the only build rule.

## Control Flow
There is no runtime flow. Kbuild evaluates `CONFIG_VIDEO_VIA_CAMERA`; when enabled as built-in or module, it compiles and links `via-camera.o` accordingly.

## Dependencies
The rule depends on Kbuild and the Kconfig symbol defined in the same directory's Kconfig file. Source-level dependencies are handled by `via-camera.c` includes.

## Integration Points
This file is the build integration point for `sources/linux/drivers/media/platform/via/via-camera.c`. It does not list extra helper objects, so the driver is implemented as a single compilation unit.

## Risks
Any future split of the VIA camera driver into multiple source files would require updating this Makefile. If the Kconfig symbol name changes, this rule must change with it or the driver will silently stop building.

## Test/Build Signals
The primary signal is that enabling `CONFIG_VIDEO_VIA_CAMERA` produces `via-camera.o` or the corresponding module. Disabling the symbol should omit the object.
