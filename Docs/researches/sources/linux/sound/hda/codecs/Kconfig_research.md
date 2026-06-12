# Research: sources/linux/sound/hda/codecs/Kconfig

## Purpose
This Kconfig file defines HD-Audio codec driver options under `SND_HDA`, including vendor-specific codecs, the generic parser, LED helper selection, and submenus for Realtek, Cirrus, HDMI, and side codecs.

## Important APIs/Data Structures
It defines config symbols such as `SND_HDA_CODEC_ANALOG`, `SIGMATEL`, `VIA`, `CONEXANT`, `SENARYTECH`, `CA0110`, `CA0132`, `CA0132_DSP`, `CMEDIA`, `CM9825`, `SI3054`, `SND_HDA_GENERIC`, and helper `SND_HDA_GENERIC_LEDS`. Several codec symbols select `SND_HDA_GENERIC`; LED-capable ones select `SND_HDA_GENERIC_LEDS`.

## Control Flow
All options are wrapped in `if SND_HDA`. Each tristate codec option presents help text and, when relevant, a comment warns built-in HDA users about module codec auto-loading. `SND_HDA_CODEC_CA0132_DSP` depends on CA0132, defaults to yes, and selects firmware/DSP loader support. The file sources additional codec family Kconfigs at the end.

## Dependencies
It depends on the top-level `SND_HDA` symbol, Kconfig select/depends semantics, firmware loader symbols for CA0132 DSP, LED class/control symbols for generic LED support, and the referenced family Kconfig files.

## Integration Points
Symbols defined here drive object selection in `sound/hda/codecs/Makefile`. The generic parser option is selected by many vendor codecs and can also be configured directly.

## Risks
`select` can enable dependencies implicitly, so codec options must only select symbols safe to force on. Built-in `SND_HDA=y` with codec drivers as modules can prevent automatic codec binding, hence the repeated comments. Firmware-dependent CA0132 DSP support needs external `ctefx.bin`.

## Test/Build Signals
Validation includes Kconfig dependency checks, builds for each codec symbol as built-in/module, and verifying sourced family Kconfigs appear. Runtime signals include expected codec driver auto-binding and firmware loading for CA0132 DSP.
