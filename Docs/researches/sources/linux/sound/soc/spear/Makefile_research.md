# Research: sources/linux/sound/soc/spear/Makefile

## Purpose
This Makefile maps ST SPEAr ASoC symbols to their platform and SPDIF driver objects.

## Important APIs/Data Structures
It builds compound objects `snd-soc-spear-pcm.o`, `snd-soc-spear-spdif-in.o`, and `snd-soc-spear-spdif-out.o` from `spear_pcm.o`, `spdif_in.o`, and `spdif_out.o`.

## Control Flow
Kbuild includes each object according to `CONFIG_SND_SPEAR_SOC`, `CONFIG_SND_SPEAR_SPDIF_IN`, and `CONFIG_SND_SPEAR_SPDIF_OUT`.

## Dependencies
It depends on the local Kconfig symbols and source files.

## Integration Points
The SPDIF drivers depend on the PCM helper object to register DMAengine PCM with SPEAr compatibility flags.

## Risks
Building SPDIF drivers without the PCM helper symbol may fail at link time if the helper object is not otherwise selected.

## Test/Build Signals
Build all SPEAr symbols as modules and built-ins to verify object naming and helper symbol resolution.
