# Research: sources/linux/sound/soc/mediatek/mt8186/mt8186-interconnection.h

## Purpose
This header defines MT8186 AFE interconnection input-port bit numbers. The DAI source files use these constants when creating `SOC_DAPM_SINGLE_AUTODISABLE` mixer switches that connect AFE sources to destination connection registers.

## Important APIs/Data Structures
- `I_*` macros map named audio sources such as I2S channels, ADDA uplink channels, DL memif channels, PCM capture channels, gain outputs, SRC outputs, and TDM input channels to bit positions.
- `I_32_OFFSET` supports connection registers whose logical input index is 32 or greater by subtracting 32 to get the bit position within the secondary register.

## Control Flow
This file has no executable control flow. It is consumed at compile time by DAPM mixer declarations in the listed DAI files. When a user enables a DAPM switch, ALSA writes the corresponding bit position in the selected `AFE_CONN*` register.

## Dependencies
There are no includes. The header relies only on the include guard `_MT8186_INTERCONNECTION_H_`.

## Integration Points
`mt8186-dai-hw-gain.c`, `mt8186-dai-i2s.c`, `mt8186-dai-pcm.c`, and `mt8186-dai-src.c` include this header for route bit positions. The numeric values align with connection register definitions in `mt8186-reg.h`.

## Risks
Some symbols intentionally alias values, such as `I_DL12_CH3` sharing the bit value of `I_DL1_CH1`, which can be surprising without the hardware matrix context. Any mismatch between these bit positions and `AFE_CONN*` register selection in DAI files would route audio incorrectly while still compiling.

## Test/Build Signals
Build signals are successful macro resolution in all DAI files. Runtime validation requires exercising DAPM mixer switches and confirming audio reaches the expected destination channels.
