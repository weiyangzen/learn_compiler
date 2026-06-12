# Research: sources/linux/sound/soc/sprd/sprd-pcm-compress.c

## Purpose
`sprd-pcm-compress.c` provides ALSA compressed-offload operations for Spreadtrum audio. It implements MP3/AAC playback support using a two-stage DMA scheme that moves data from userspace to DDR, then to always-on IRAM, then to the DSP FIFO while allowing the application processor to sleep longer.

## Important APIs/Data Structures
- `struct sprd_compr_stream` is per-compressed-stream state: ALSA stream pointer, DSP operation table, two DMA channels, IRAM and DDR DMA buffers, DSP play-info buffer, and byte counters.
- `struct sprd_compr_dma` stores one DMA channel, descriptor, cookie, link-list memory, and transfer length.
- `sprd_platform_compress_ops` exports `.open`, `.free`, `.set_params`, `.trigger`, `.pointer`, `.copy`, `.get_caps`, and `.get_codec_caps` to the PCM platform component in `sprd-pcm-dma.c`.
- The file consumes `struct sprd_compr_ops` supplied by the CPU DAI driver data to call DSP-side `open`, `close`, `start`, `stop`, `pause`, `drain`, and `set_params`.

## Control Flow
Open coerces a 32-bit DMA mask, allocates stream state, allocates the stage-0 IRAM area and stage-1 DDR area, derives link-list and play-info addresses from those buffers, and opens the DSP stream with a drain callback. `set_params` configures DMA channel 1 first for DDR-to-IRAM and channel 0 second for IRAM-to-DSP-FIFO, then passes codec and play-info parameters to the DSP ops. `copy` fills IRAM up to one fragment before wrapping writes through the larger DDR buffer. Start submits and issues both DMA descriptors from channel 1 down to channel 0, then starts the DSP stream; stop/pause/resume/drain terminate or control DMA and forward state to the DSP. Pointer reports copied bytes and DSP playback position from the shared IRAM play-info structure.

## Dependencies
The implementation depends on ALSA compressed offload APIs, DMAengine, Spreadtrum DMA link-list flags from `<linux/dma/sprd-dma.h>`, coherent/IRAM audio DMA buffers, and the shared declarations in `sprd-pcm-dma.h`. It only supports `SND_COMPRESS_PLAYBACK` in trigger logic.

## Integration Points
The file is integrated through `sprd_platform_compress_ops`, referenced by the `sprd_soc_component` in `sprd-pcm-dma.c`. Runtime DSP hooks and DMA endpoint definitions arrive through `struct sprd_compr_data` stored as CPU DAI drvdata. Userspace sees the standard ALSA compress interface, with advertised MP3 and AAC codecs and fragment limits.

## Risks
Several pointer calculations place DMA link-list and play-info areas at `buffer.area + *_SIZE`, which is immediately after the allocated size as named; this relies on the intended layout but is an area to audit carefully against allocation sizes. The scatterlist configuration writes identical DMA addresses for both entries, so correctness depends on Spreadtrum DMA link-list semantics. Copy accounting is manual and wraparound-sensitive. Only channel 1 has a wakeup callback, so no-wake mode and fragment-elapsed behavior need hardware validation.

## Test/Build Signals
Build signals require the Spreadtrum PCM component and compress support. Runtime checks include `compress_open`, `set_params` for MP3/AAC, successful DMA channel requests for both configured names, fragment elapsed callbacks on stage-1 completion, correct drain notification from DSP callback, and clean pause/resume/stop without leaked DMA channels.
