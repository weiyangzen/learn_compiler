# Research: sources/linux/include/sound/dmaengine_pcm.h

## Purpose
This header is the shared ALSA SoC helper interface for PCM devices backed by Linux dmaengine channels. It provides conversion helpers, registration APIs, runtime operations, DAI DMA data structures, and configuration flags used by many ASoC platform drivers.

## Important APIs/Data Structures
The inline `snd_pcm_substream_to_dma_direction()` maps playback to `DMA_MEM_TO_DEV` and capture to `DMA_DEV_TO_MEM`. Exported helpers cover hwparams-to-DMA config, trigger, pointer, open/close/sync-stop, channel request/get, runtime hw refinement, and component registration/unregistration including devm variants. `struct snd_dmaengine_dai_dma_data` describes FIFO address, bus width, burst, filter, channel name, FIFO size, packed-transfer flag, peripheral config, and port window. `struct snd_dmaengine_pcm_config` carries callbacks and PCM defaults. `struct dmaengine_pcm` is the registered component state.

## Control Flow
Typical flow is: platform driver registers a dmaengine PCM component with config and flags, ALSA opens a substream, a DMA channel is requested, hwparams are translated into `dma_slave_config`, trigger starts/stops DMA, pointer reports progress, and close releases or retains the channel depending on helper used.

## Dependencies
The header includes ALSA PCM and SoC headers plus `<linux/dmaengine.h>`. It depends on dmaengine channel APIs, ALSA PCM runtime structures, and ASoC component registration.

## Integration Points
ASoC CPU DAI and platform drivers use this header to avoid custom PCM DMA plumbing. It integrates DAI DMA metadata, device-tree or compatibility channel request paths, PCM hardware constraints, and optional sample processing callbacks with ALSA PCM operations.

## Risks
Misconfigured DMA address, burst, bus width, or packed-transfer flag can corrupt audio samples or advertise unsupported formats. Half-duplex and no-DT/compat flags affect channel allocation behavior and can break platforms if set inconsistently. Pointer helpers that ignore residue trade accuracy for controller compatibility.

## Test/Build Signals
Build signals are many ASoC drivers compiling against the helper APIs. Runtime signals include successful DMA channel request, hwparams producing valid `dma_slave_config`, stable period interrupts and PCM pointers, clean trigger stop/sync-stop behavior, and playback/capture loop tests without underruns or residue-related drift.
