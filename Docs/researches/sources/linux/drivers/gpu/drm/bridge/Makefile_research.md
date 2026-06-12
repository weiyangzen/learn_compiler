# Research: sources/linux/drivers/gpu/drm/bridge/Makefile

## Purpose
The bridge Makefile maps Kconfig symbols to bridge driver objects and subdirectories.

## Important APIs/Data Structures
It defines object rules such as `obj-$(CONFIG_DRM_AUX_BRIDGE) += aux-bridge.o`, composite `tda998x-y := tda998x_drv.o`, and subdirectory recursion for `adv7511/`, `analogix/`, `cadence/`, `imx/`, and `synopsys/`.

## Control Flow
Kbuild evaluates each `obj-$(CONFIG_...)` assignment based on configuration. Subdirectories listed under `obj-y` are always descended into, but their own Makefiles gate final objects by sub-Kconfig symbols.

## Dependencies
The file depends on symbols defined by `bridge/Kconfig` and sourced subdirectory Kconfigs. Object names must match source files in this directory and child directories.

## Integration Points
It is the build linkage between Kconfig choices and actual bridge driver compilation. Composite object definitions keep multi-file drivers as one module/object.

## Risks
Missing entries cause configured drivers not to build. Stale object names cause build failures. Always descending into subdirectories relies on those sub-Makefiles to avoid compiling disabled drivers.

## Test/Build Signals
`allmodconfig` and per-symbol module builds are the primary signals. Linker errors reveal missing objects or unresolved composite membership.
