# Research: sources/linux/sound/soc/au1x/dma.c

## Purpose
This file implements the legacy PCM DMA platform component for Au1000/Au1500/Au1100 audio. It uses the older Au1000 DMA API with a circular software period list and double-buffer hardware programming.

## Important APIs and Data Structures
- `struct pcm_period` describes one DMA period start address, relative end offset, and next pointer.
- `struct audio_stream` tracks one playback or capture stream, including DMA channel, substream, current circular period pointer, period size, and period count.
- `struct alchemy_pcm_ctx` owns two `audio_stream` instances.
- `alchemy_pcm_soc_component` supplies open, close, hw_params, hw_free, trigger, pointer, and pcm_new callbacks.

## Control Flow
Open fetches DMA IDs from the CPU DAI, requests an Au1000 DMA channel with an interrupt callback, clears non-cacheable mode, and installs PCM constraints. `hw_params()` builds or reuses a circular period list from the runtime DMA area. Trigger start initializes and starts double-buffered DMA using the first two periods; trigger stop disables DMA. IRQ handling advances the circular period pointer, reloads the completed DMA buffer, handles missed interrupts by restarting DMA, and calls `snd_pcm_period_elapsed()`. `hw_free()` releases the period list, and close frees the DMA channel.

## Dependencies
The file depends on the legacy Au1000 DMA API, ASoC component PCM APIs, platform devices, continuous DMA buffers, and CPU DAI drivers providing DMA ID arrays.

## Integration Points
The platform driver is `alchemy-pcm-dma`. Legacy machine drivers such as DB1000 bind to `alchemy-pcm-dma.0`, while AC97C/I2SC DAI startup callbacks provide the DMA IDs consumed by open.

## Risks
The code converts `runtime->dma_area` with `virt_to_phys()` rather than using the DMA address, which is platform-specific. The period list is manually allocated and circular, so allocation failure must release partial state correctly. Pointer calculation depends on `relative_end` and DMA residue semantics. Missed interrupts trigger a DMA restart that may cause audible discontinuity.

## Test and Build Signals
Build with `SND_SOC_AU1XAUDIO` should include this component. Runtime checks should cover period-list creation/freeing, DMA request/free paths, playback and capture interrupts, pointer behavior, missed interrupt logging, and DB1000 AC97 playback/capture.
