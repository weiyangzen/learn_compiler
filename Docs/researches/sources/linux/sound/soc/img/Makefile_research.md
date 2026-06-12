# Research: sources/linux/sound/soc/img/Makefile

## Purpose
This Makefile maps IMG ASoC Kconfig symbols to controller and codec object files.

## Important APIs/Data Structures
The file uses Kbuild `obj-$(CONFIG_...)` assignments for `img-i2s-in.o`, `img-i2s-out.o`, `img-parallel-out.o`, `img-spdif-in.o`, `img-spdif-out.o`, and `pistachio-internal-dac.o`.

## Control Flow
Kbuild evaluates each config symbol and includes the corresponding object when enabled as built-in or module.

## Dependencies
It depends on symbols declared in the adjacent IMG Kconfig file and on each listed C source file existing with matching names.

## Integration Points
This is the local build connection for all IMG files in this work item.

## Risks
There are no aggregate modules here, so any config/source rename mismatch directly removes a driver from the build.

## Test/Build Signals
Enabling each IMG config option should cause its object file to appear in the build output or module set.
