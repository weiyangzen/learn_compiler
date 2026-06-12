# Research: sources/linux/sound/soc/fsl/fsl_asrc_dma.c

## Purpose

This file implements the ASRC ASoC PCM component driver that connects ALSA DPCM front-end streams to ASRC hardware FIFOs and back-end audio devices through DMAengine. It provides PCM buffer setup, open/close, hw_params/hw_free, trigger, and pointer callbacks for the component exported as `fsl_asrc_component`.

## Important APIs and Data Structures

- `snd_imx_hardware` defines ASRC PCM runtime capabilities, DMA buffer size, period limits, mmap support, and interleaved/block-transfer flags.
- `filter()` selects general-purpose IMX DMA channels and attaches `imx_dma_data`.
- `fsl_asrc_dma_complete()` advances `pair->pos` by period bytes and calls `snd_pcm_period_elapsed()`.
- `fsl_asrc_dma_prepare_and_submit()` prepares cyclic front-end DMA and cyclic device-to-device back-end DMA descriptors.
- `fsl_asrc_dma_trigger()` submits or terminates both IN and OUT DMA channels on ALSA trigger commands.
- `fsl_asrc_dma_hw_params()` is the central DMA configuration routine. It discovers the DPCM back-end DMA data, configures the ASRC-facing front-end channel, derives/reuses the back-end channel, and configures device-to-device transfer widths and addresses.
- `fsl_asrc_dma_startup()` allocates a pair, reserves a temporary pair/channel to refine hardware parameters, and installs runtime private data.
- `fsl_asrc_dma_shutdown()`, `fsl_asrc_dma_hw_free()`, `fsl_asrc_dma_pcm_pointer()`, and `fsl_asrc_dma_pcm_new()` complete the PCM component lifecycle.

## Control Flow

On `pcm_new`, the driver temporarily requests an ASRC pair and DMA channel to allocate a fixed DMA buffer for the PCM. On open, it allocates a pair plus pair-private storage, temporarily requests a pair and DMA channel, refines runtime hardware constraints, releases the temporary resources, and leaves the pair context in `runtime->private_data`.

During `hw_params`, the DPCM back-end runtime is searched to obtain the real hardware DAI and DMA data. The ASRC front-end DMA data is rewritten to point at the ASRC FIFO opposite the stream direction. The driver requests/configures the front-end channel and then either constructs an SDMA device-to-device channel from request numbers or reuses/requests an EDMA back-end channel. Trigger prepares/submits both channels and starts them, while stop terminates both channels. `hw_free` releases channels and close frees the pair.

## Dependencies

This file depends on DMAengine, IMX DMA/SDMA private data, ASoC DPCM APIs, `snd_dmaengine_pcm_prepare_slave_config()`, ALSA PCM helpers, and the callback/data contract in `fsl_asrc_common.h`. It expects `fsl_asrc.c` to provide valid `get_dma_channel()` and `get_fifo_addr()` callbacks and SoC flags for EDMA versus SDMA behavior.

## Integration Points

- Exported `fsl_asrc_component` is registered by `fsl_asrc.c`.
- ASRC DAI `snd_soc_dai_init_dma_data()` supplies base DMA data used by this component.
- Back-end hardware DAIs provide real DMA data through the DPCM graph.
- SDMA paths use `imx_dma_data` request ids and `__dma_request_channel()`; EDMA paths can reuse the DMAengine PCM component channel directly.
- ASRC FIFO addresses come from `asrc->paddr + asrc->get_fifo_addr(direction, index)`.

## Risks

- `hw_params` can leak or leave partially configured DMA channels if an error occurs after requesting one channel and before later cleanup callbacks run.
- Direction handling uses `dir` and `!dir` to represent back-end and front-end sides; this is compact but easy to break when modifying playback/capture code.
- Reusing a back-end DMA channel depends on `snd_soc_lookup_component_nolocked()` and DMAengine PCM internals; graph-card dummy CPU DAIs require the codec DAI fallback in this file.
- The temporary pair allocation in startup must be released before real `hw_params` pair allocation; stale entries in `asrc->pair[]` block later streams.
- The placeholder `dmaengine_prep_dma_cyclic(..., 0xffff, 64, 64, DMA_DEV_TO_DEV, 0)` for back-end cyclic setup relies on channel configuration done earlier.

## Test and Build Signals

- Build should verify the exported `fsl_asrc_component` resolves and the file is linked with ASRC core.
- Runtime tests should cover playback and capture through DPCM ASRC, SDMA and EDMA SoCs, graph-card dummy back-end CPU DAI cases, pause/resume, mmap buffer use, and period elapsed accounting.
- Failure logs to watch include `failed to get the substream of Back-End`, `failed to request DMA channel`, `failed to config DMA channel for Back-End`, and `failed to refine runtime hwparams`.
