# Research: sources/linux/sound/core/pcm_dmaengine.c

## Purpose
`pcm_dmaengine.c` provides helper APIs for ALSA PCM drivers backed by Linux dmaengine. It converts PCM hw params into DMA slave configuration, manages per-substream DMA runtime data, implements common trigger and pointer callbacks, requests/releases DMA channels, and refines PCM hardware capabilities from DMA slave capabilities.

## Important APIs and Data Structures
- `struct dmaengine_pcm_runtime_data` stores the DMA channel, active cookie, and fallback byte position.
- `snd_dmaengine_pcm_get_chan()` returns the channel for a substream.
- `snd_hwparams_to_dma_slave_config()` maps sample physical width and stream direction into DMA bus width and direction.
- `snd_dmaengine_pcm_set_config_from_dai_data()` copies DAI DMA address, burst, port window, width, and peripheral config into `dma_slave_config`.
- `snd_dmaengine_pcm_trigger()` implements start, stop, suspend, resume, pause, and release commands.
- `snd_dmaengine_pcm_pointer()` reports hardware position from DMA residue and in-flight bytes.
- `snd_dmaengine_pcm_open()` and close helpers allocate/free runtime private data and optionally release channels.
- `snd_dmaengine_pcm_refine_runtime_hwparams()` masks PCM formats using DMA supported address widths.

## Control Flow
Drivers call open with a DMA channel, which constrains periods to integer values and stores runtime private data. On start, `snd_dmaengine_pcm_trigger()` prepares a cyclic DMA descriptor over the PCM runtime DMA buffer, installs a period-elapsed callback unless period wakeups are disabled, submits the descriptor, and issues pending work. Pause/resume/suspend/stop commands map to dmaengine pause, resume, terminate, or synchronize operations.

Pointer reporting asks dmaengine for transaction status and residue. If the transfer is active or paused, the PCM position is buffer size minus residue and runtime delay is updated from in-flight bytes. The deprecated no-residue pointer only returns the callback-maintained period position.

## Dependencies
- Linux dmaengine APIs from `<linux/dmaengine.h>`.
- ALSA PCM and ASoC DMA data types from `<sound/pcm.h>`, `<sound/pcm_params.h>`, `<sound/soc.h>`, and `<sound/dmaengine_pcm.h>`.
- DMA buffers are expected to be configured in `substream->runtime`.

## Integration Points
- Exported helper symbols are used by platform and ASoC PCM drivers.
- DAI drivers provide `struct snd_dmaengine_dai_dma_data`.
- PCM core calls driver-provided trigger/pointer/open/close callbacks, which can directly use these helpers.
- `snd_pcm_period_elapsed()` is called from the DMA completion callback to wake ALSA period handling.

## Risks
- `runtime->private_data` is owned by this helper after open; drivers must not use it for unrelated state.
- Pointer accuracy depends on DMA residue support; the no-residue fallback is explicitly deprecated.
- Suspend behavior changes depending on `SNDRV_PCM_INFO_PAUSE`; unsupported pause terminates DMA asynchronously.
- Format refinement assumes DMA address-width bitmasks correspond to physical sample widths.

## Test and Build Signals
- Build requires dmaengine and ALSA PCM support; module exports GPL symbols.
- Test start/stop, pause/resume, suspend, cyclic period callbacks, no-period-wakeup mode, and close while paused.
- Validate `hw.formats` refinement against DMA controllers with and without reported slave caps.
