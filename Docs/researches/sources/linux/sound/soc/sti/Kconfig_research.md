# Research: sources/linux/sound/soc/sti/Kconfig

## Purpose
This Kconfig fragment declares the STMicroelectronics STI ASoC platform option for uniperipheral audio blocks.

## Important APIs/Data Structures
- `menuconfig SND_SOC_STI` is a tristate option named `STI`.
- It depends on `SND_SOC` and either `ARCH_STI` or `COMPILE_TEST`.
- It selects `SND_SOC_GENERIC_DMAENGINE_PCM`.

## Control Flow
When enabled, the Makefile builds the STI uniperipheral component containing the common driver plus player and reader implementations. As a `menuconfig`, it can act as the parent for future STI suboptions, though none are present in this file.

## Dependencies
The audio stack must include ASoC support. Runtime usage targets STI SoCs such as STIH416/STIH407, while compile-test allows broader architecture build coverage.

## Integration Points
The symbol is consumed by `sources/linux/sound/soc/sti/Makefile` to build `snd-soc-sti.o`, which registers platform support for multiple `st,stih407-*` compatible strings.

## Risks
The single switch controls both playback player and capture reader code. Any build issue in one part disables the whole STI audio platform unless further symbols are introduced.

## Test/Build Signals
Set `CONFIG_SND_SOC_STI=y` or `m` under `ARCH_STI` and under `COMPILE_TEST` to confirm all three STI source files link into `snd-soc-sti`.
