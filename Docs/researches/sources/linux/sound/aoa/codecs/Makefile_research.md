# Research: sources/linux/sound/aoa/codecs/Makefile

## Purpose
Builds AOA codec modules.

## Important APIs/Data Structures
Maps codec objects to `snd-aoa-codec-onyx.o`, `snd-aoa-codec-tas.o`, and `snd-aoa-codec-toonie.o`.

## Control Flow
Kbuild includes each codec module based on its `CONFIG_SND_AOA_*` symbol.

## Dependencies
Depends on codec source files and Kconfig selections.

## Integration Points
Entered from `sound/aoa/Makefile`; codec modules register `aoa_codec` instances with the AOA core.

## Risks
Object naming controls module aliases and load behavior; mismatch would prevent expected codec registration.

## Test/Build Signals
Build outputs are the three codec module objects according to enabled symbols.
