# Research: sources/linux/sound/soc/mediatek/mt8183/mt8183-interconnection.h

## Purpose
This header defines MT8183 AFE interconnection input indexes used by DAPM mixer controls. These constants map logical source channel names such as DL, ADDA, PCM, I2S, and gain outputs to bit positions in AFE connection registers.

## Important APIs and data structures
The file contains `#define` constants only. Examples include `I_I2S0_CH1`, `I_ADDA_UL_CH1`, `I_DL1_CH1`, `I_DL2_CH2`, `I_PCM_1_CAP_CH1`, `I_PCM_2_CAP_CH2`, `I_DL3_CH1`, and `I_I2S2_CH2`. There are no functions or structs.

## Control flow
There is no executable control flow. DAI files include this header and pass the constants to `SOC_DAPM_SINGLE_AUTODISABLE()` mixer definitions, where each constant becomes the bit shift for a selectable interconnect source.

## Dependencies
The header has no external include dependency beyond its include guard. Its consumers rely on the constants matching the hardware register layout in `mt8183-reg.h`.

## Integration points
`mt8183-afe-pcm.c`, `mt8183-dai-adda.c`, `mt8183-dai-i2s.c`, and `mt8183-dai-pcm.c` use these constants to define DAPM routes through `AFE_CONN*` registers. This header is the shared naming layer that keeps channel bit positions consistent across DAI blocks.

## Risks
The constants are raw bit indexes; an incorrect value silently routes audio from or to the wrong channel. Because these are compile-time constants, DAPM route names can look correct while register bits are wrong. Adding new interconnects requires matching hardware documentation and corresponding register definitions.

## Test and build signals
Build signals are limited to successful preprocessing by consumers. Runtime validation requires exercising DAPM mixer paths and confirming expected audio routing for DL, ADDA capture, PCM capture, I2S capture, and HDMI/TDM-related paths.
