# Research: sources/linux/sound/soc/sprd/Kconfig

## Purpose
This Kconfig fragment defines Spreadtrum ASoC platform and MCDT support.

## Important APIs/Data Structures
`SND_SOC_SPRD` is a tristate option for Spreadtrum SoC audio, depends on `ARCH_SPRD || COMPILE_TEST`, and selects `SND_SOC_COMPRESS`. `SND_SOC_SPRD_MCDT` is a tristate option for multi-channel data transfer and depends on `SND_SOC_SPRD`.

## Control Flow
There is no runtime flow. Kconfig controls compilation of the Spreadtrum PCM/compress platform and MCDT support objects.

## Dependencies
The platform depends on ASoC and compressed audio support. MCDT depends on the base Spreadtrum SoC audio symbol.

## Integration Points
The symbols map to `snd-soc-sprd-platform.o` and `sprd-mcdt.o` in the local Makefile.

## Risks
Selecting `SND_SOC_SPRD` pulls compress support even if only PCM is used. MCDT users must ensure the base platform is enabled.

## Test/Build Signals
Build under `ARCH_SPRD` and `COMPILE_TEST` with and without MCDT. Runtime signal is platform PCM/compress registration and MCDT availability for audio subsystem transfers.
