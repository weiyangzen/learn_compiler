# Research: sources/linux/sound/aoa/core/Makefile

## Purpose
Builds the core Apple Onboard Audio module.

## Important APIs/Data Structures
Defines aggregate `snd-aoa.o` from `core.o`, `alsa.o`, `gpio-pmf.o`, and `gpio-feature.o`.

## Control Flow
Kbuild includes the aggregate when `CONFIG_SND_AOA` is enabled.

## Dependencies
Depends on AOA core, ALSA helper, and GPIO backend source files.

## Integration Points
Entered from `sound/aoa/Makefile`; exports symbols consumed by AOA codecs and fabric modules.

## Risks
All GPIO backends are built into the core aggregate, so missing platform helper dependencies would affect the main AOA module.

## Test/Build Signals
Build output is `snd-aoa.o` with the four listed objects.
