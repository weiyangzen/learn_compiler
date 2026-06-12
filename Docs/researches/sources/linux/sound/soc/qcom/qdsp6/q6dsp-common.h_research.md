# Research: sources/linux/sound/soc/qcom/qdsp6/q6dsp-common.h

## Purpose
`q6dsp-common.h` defines shared PCM channel constants and declares qdsp6 helper functions for channel maps and HDMI channel allocation.

## Important APIs and Data Structures
The header defines `PCM_MAX_NUM_CHANNEL`, `PCM_CHANNEL_NULL`, and speaker position constants such as `PCM_CHANNEL_FL`, `PCM_CHANNEL_FR`, `PCM_CHANNEL_FC`, `PCM_CHANNEL_LFE`, `PCM_CHANNEL_LS`, `PCM_CHANNEL_RS`, `PCM_CHANNEL_LB`, and `PCM_CHANNEL_RB`. It declares `q6dsp_map_channels()` and `q6dsp_get_channel_allocation()`.

## Control Flow
There is no runtime control flow. The constants provide the semantic values consumed by helper implementation and DSP media-format payload builders.

## Dependencies
It includes `<linux/kernel.h>` for kernel type context. The implementation is in `q6dsp-common.c`.

## Integration Points
`q6asm.h` includes this header, and `q6asm.c` and APM/LPASS DAI code rely on the constants or helper prototypes. The values must match the DSP firmware's expected channel identifiers.

## Risks
Several qdsp6 headers duplicate PCM channel constants, creating drift risk if one copy changes. The maximum channel count is fixed at 8, so wider-channel formats would need coordinated changes.

## Test and Build Signals
Build validation is clean inclusion and no macro conflicts. Runtime validation is indirect through successful media-format commands for 1 to 8 channel PCM where supported.
