# Research: sources/linux/include/linux/platform_data/davinci_asp.h

## Purpose
This header describes platform data for TI DaVinci McASP audio serial ports. It supplies DMA offsets, event queues, SRAM use, serializer layout, audio modes, and hardware variant data.

## Important APIs/data structures
- `struct davinci_mcasp_pdata` includes TX/RX DMA offsets and channels, event queue IDs, channel-combine control, playback/capture SRAM sizing and pool, I2S clock behavior, TDM slot counts, op mode, serializer directions/count, hardware version, and FIFO event counts.
- `snd_platform_data` is temporarily defined as `davinci_mcasp_pdata` for older arch users.
- Version constants `MCASP_VERSION_1` through `MCASP_VERSION_OMAP`, mode constants `INACTIVE_MODE`, `TX_MODE`, `RX_MODE`, and McASP mode constants `DAVINCI_MCASP_IIS_MODE`/`DAVINCI_MCASP_DIT_MODE` encode hardware and stream choices.

## Control flow
Board code fills this structure for a McASP device. The audio driver reads DMA/event/SRAM settings during probe, configures serializers and clock mode, and uses TDM/op-mode/version fields while starting playback or capture.

## Dependencies
The header includes `<linux/genalloc.h>` for `struct gen_pool`, used when platform SRAM is available for audio buffering.

## Integration points
ALSA SoC McASP platform drivers consume the pdata, EDMA/DMA setup uses the queue/channel fields, and platform SRAM allocation uses the provided `gen_pool` and sizes.

## Risks
Serializer direction arrays and counts must match hardware routing. Enabling channel combine changes historical left/right behavior after underruns. I2S accurate-clock mode is only valid for specific clock/FS output configurations.

## Test/build signals
Build signals include McASP driver compilation with this pdata. Runtime checks should cover playback/capture DMA setup, serializer direction programming, SRAM-backed buffering when requested, and audio channel ordering under underrun conditions.
