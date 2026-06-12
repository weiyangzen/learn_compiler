# Research: sources/linux/sound/soc/sof/xtensa/Makefile

## Purpose
This Makefile builds the SOF Xtensa DSP architecture support module/object.

## Important APIs/Data Structures
It defines `snd-sof-xtensa-dsp-y := core.o` and adds `snd-sof-xtensa-dsp.o` when `CONFIG_SND_SOC_SOF_XTENSA` is enabled.

## Control Flow
There is no runtime flow. Kbuild compiles `core.c` into the Xtensa support object selected by Kconfig.

## Dependencies
It depends on the `SND_SOC_SOF_XTENSA` Kconfig symbol and the local `core.c` implementation.

## Integration Points
The produced object exports `sof_xtensa_arch_ops` for SOF core crash reporting.

## Risks
If platform Kconfig does not select `SND_SOC_SOF_XTENSA`, SOF core paths that expect Xtensa architecture ops cannot link or cannot decode crashes depending on how the platform references them.

## Test/Build Signals
Kbuild should produce `snd-sof-xtensa-dsp.o` for built-in or module configurations. Link validation should confirm the `SND_SOC_SOF_XTENSA` namespace export is available.
