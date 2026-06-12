# Research: sources/linux/drivers/gpu/drm/tiny/Makefile

## Purpose
Maps tiny DRM Kconfig symbols to object files.

## Important APIs/Data Structures
`obj-$(CONFIG_DRM_APPLETBDRM) += appletbdrm.o` is the relevant entry for Apple Touch Bar DRM. Additional entries map other tiny DRM symbols to their object files.

## Control Flow
No runtime flow exists. Kbuild conditionally compiles objects according to enabled config symbols.

## Dependencies
Depends on the symbols declared in `tiny/Kconfig` and the corresponding source files in the directory.

## Integration Points
Connects `DRM_APPLETBDRM` to `appletbdrm.c` and the wider kernel DRM build.

## Risks
Spacing is mostly cosmetic, but incorrect symbol/object names silently omit or misbuild drivers. This Makefile includes unrelated tiny drivers, so scoped edits matter.

## Test/Build Signals
Successful build with `CONFIG_DRM_APPLETBDRM=y/m` should compile `appletbdrm.o`.
