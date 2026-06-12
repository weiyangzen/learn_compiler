# Research: sources/linux/sound/ppc/snd_ps3.h

## Purpose
This header defines PS3 audio driver shared types, channel/fill enums, DMA/FIFO sizing constants, volume constants, and DMA region sizing used by `snd_ps3.c`.

## Important APIs/Data Structures
- `enum snd_ps3_out_channel` names SPDIF and serial output channels.
- `enum snd_ps3_dma_filltype` distinguishes first-fill versus running DMA and silent versus PCM data.
- `enum snd_ps3_ch` indexes left and right channel arrays.
- `struct snd_ps3_avsetting_info` caches PS3 AV audio channel, rate, width, format, source, and IEC958 channel-status bytes.
- `struct snd_ps3_card_info` stores the PS3 device, ALSA card/PCM/substream, MMIO mapping, IRQ outlet, AV settings, DMA ring state, null buffer, and startup delay.
- FIFO, DMA block, preallocation, and IOID constants define buffer programming limits.

## Control Flow
There is no executable control flow. `snd_ps3.c` uses these definitions to allocate state, split channel buffers, decide DMA fill behavior, and size PCM/null buffers.

## Dependencies
The header depends on Linux IRQ return definitions and PS3/ALSA types included by the C file. Its DMA sizing constants depend on register masks from `snd_ps3_reg.h` when calculating maximum DMA blocks.

## Integration Points
`snd_ps3.c` includes this header before `snd_ps3_reg.h` and uses every major structure in probe, PCM callbacks, DMA programming, IRQ handling, and AV setup. Kconfig's default start delay is stored in `struct snd_ps3_card_info::start_delay`.

## Risks
The channel arrays are fixed at two channels and assume noninterleaved stereo. Preallocation and region-size constants must remain large enough for the advertised PCM hardware constraints. Any change to FIFO stage/block size affects interrupt cadence, period sizing, and DMA programming.

## Test/Build Signals
Build validation is successful compilation of `snd_ps3.c`. Runtime validation includes correct noninterleaved left/right buffer addressing, valid DMA region allocation size, and playback period timing consistent with the FIFO and stage constants.
