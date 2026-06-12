# Research: sources/linux/sound/soc/sophgo/Makefile

## Purpose
This Makefile maps Sophgo ASoC Kconfig symbols to object files.

## Important APIs/Data Structures
It builds `cv1800b-tdm.o`, `cv1800b-sound-adc.o`, and `cv1800b-sound-dac.o` based on their corresponding Kconfig symbols.

## Control Flow
Kbuild includes each object only when its `CONFIG_SND_SOC_CV1800B_*` symbol is enabled.

## Dependencies
It depends on `sophgo/Kconfig` for symbol definition and the local C source files for implementation.

## Integration Points
The objects register ASoC platform and codec drivers for Sophgo CV1800B/SG2002 audio blocks.

## Risks
Object names must match module names referenced by Kconfig help and user expectations. Missing dependencies in Kconfig would show up here as compile failures.

## Test/Build Signals
Compile with all three Sophgo symbols enabled to validate the object mapping and module generation.
