# Research: sources/linux/sound/soc/au1x/dbdma2.c

## Purpose
This file implements the PCM platform component for Au12x0/Au1550 PSC audio using the Alchemy descriptor-based DMA controller. It allocates DBDMA channels, queues cyclic periods, tracks PCM position, and exposes ASoC component PCM callbacks.

## Important APIs and Data Structures
- `struct au1xpsc_audio_dmadata` stores the DBDMA device ID, channel handle, PCM substream, current/queued period indices, DMA area addresses, position, period count/size, and active sample width.
- `au1xpsc_pcm_hardware` defines supported mmap/interleaved/batch PCM constraints.
- `au1xpsc_soc_component` implements `.open`, `.close`, `.hw_params`, `.prepare`, `.trigger`, `.pointer`, and `.pcm_new`.
- Queue helpers `au1x_pcm_queue_tx()` and `au1x_pcm_queue_rx()` submit source or destination descriptors.

## Control Flow
Open obtains the per-stream DBDMA ID from the CPU DAI DMA data and applies hardware constraints. `hw_params()` reallocates the DBDMA channel if sample width changed, records runtime DMA address and period geometry, and resets counters. Prepare resets the DBDMA channel and queues two initial descriptors. Trigger starts or stops the channel. TX/RX callbacks advance period position, notify ALSA via `snd_pcm_period_elapsed()`, and queue the next period. Close frees the DBDMA channel and descriptor ring.

## Dependencies
The file depends on ASoC component PCM APIs, the Au1xxx DBDMA API, platform devices, managed DMA buffers, and CPU DAI drivers that provide stream-specific DMA IDs.

## Integration Points
The component registers as platform driver `au1xpsc-pcm`. PSC AC97 and PSC I2S DAI drivers attach DMA IDs in their startup callbacks; DB1200-family machine drivers name platform instances such as `au1xpsc-pcm.1`.

## Risks
DBDMA device width is fixed when the descriptor ring is allocated, so sample-width changes force channel reallocation. Only two descriptors are queued initially, making callback timing important. Position tracking is maintained by callbacks rather than queried from hardware. 24-bit samples are promoted to 32-bit DBDMA width.

## Test and Build Signals
Build with `SND_SOC_AU1XPSC` should compile this component. Runtime validation should cover open/close for playback and capture, `hw_params()` width changes, period callbacks, pointer monotonicity/wrap, trigger start/stop, and DB1200 PSC AC97/I2S playback or capture.
