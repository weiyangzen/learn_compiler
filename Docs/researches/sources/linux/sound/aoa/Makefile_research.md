# Research: sources/linux/sound/aoa/Makefile

## Purpose
Selects Apple Onboard Audio subdirectories for build.

## Important APIs/Data Structures
Uses `obj-$(CONFIG_SND_AOA)` for `core/`, `fabrics/`, and `codecs/`, plus `obj-$(CONFIG_SND_AOA_SOUNDBUS)` for `soundbus/`.

## Control Flow
Kbuild descends into AOA core/fabric/codec directories when the top-level driver is enabled, and soundbus only when its symbol is selected.

## Dependencies
Depends on AOA Kconfig symbols and subdirectory Makefiles.

## Integration Points
Connected from top-level `sound/Makefile` through `obj-$(CONFIG_SND_AOA) += aoa/`.

## Risks
Core/fabric/codec directories are all tied to `SND_AOA`; individual codec Makefiles still gate concrete modules by codec config.

## Test/Build Signals
Build logs should show `core`, `fabrics`, `codecs`, and optionally `soundbus` subdir traversal.
