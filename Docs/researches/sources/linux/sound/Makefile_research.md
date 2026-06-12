# Research: sources/linux/sound/Makefile

## Purpose
Top-level Kbuild file selecting sound subsystem objects and directories.

## Important APIs/Data Structures
Uses `obj-$(CONFIG_SOUND)`, `obj-$(CONFIG_SND)`, `obj-$(CONFIG_SND_AOA)`, `obj-$(CONFIG_AC97_BUS)`, and `obj-$(CONFIG_AC97_BUS_NEW)` assignments.

## Control Flow
Sound core, ALSA subdirectories, AOA, legacy AC97 bus, new AC97 bus, and `last.o` are included based on config symbols.

## Dependencies
Depends on Kbuild and symbols from `sound/Kconfig`; ALSA directory order is encoded in the `obj-$(CONFIG_SND)` list.

## Integration Points
Connects top-level sound configuration to concrete subtree builds, including the files in `sound/ac97` and `sound/aoa` listed in this work item.

## Risks
Directory ordering can affect built-in init order and symbol availability. `ac97_bus.o` is intentionally buildable without full sound support.

## Test/Build Signals
A kernel build should show expected objects/directories under `sound/` for the enabled symbols.
