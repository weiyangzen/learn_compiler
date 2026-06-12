# Research: sources/linux/sound/soc/sof/pcm.c

## Purpose
Implements the SOF ASoC component PCM operations, bridging ALSA PCM lifecycle events with SOF topology widgets, IPC PCM ops, platform DMA ops, and runtime PM.

## Important APIs/Data Structures
Key APIs include `snd_sof_pcm_period_elapsed()`, `sof_pcm_free_all_streams()`, `sof_pcm_dai_link_fixup()`, and `snd_sof_new_platform_drv()`. Uses `struct snd_sof_pcm`, `struct snd_sof_pcm_stream`, topology `sof_ipc_pcm_ops`, DAPM widget lists, page tables, and ALSA runtime hw params.

## Control Flow
Open applies topology caps and platform open. Hw_params boots firmware if needed, frees stale prepared streams on repeated params, applies platform params, prepares connected widgets, configures host DMA, and creates page tables. Prepare reuses saved params, sets up widget lists, and sends IPC hw_params. Trigger orders platform DMA and IPC differently by command and IPC policy flags. Hw_free/close tear down DSP PCM state, platform DMA, widget lists, and period work.

## Dependencies
Depends on SOF topology lookup/setup, IPC PCM ops, platform PCM ops from `ops.h`, ALSA DAPM/PCM APIs, runtime PM, page-table helpers, and tracepoints.

## Integration Points
Installed into `sdev->plat_drv` by `snd_sof_new_platform_drv()`. Used by all SOF platform drivers and by nocodec BE fixups.

## Risks
Balanced widget prepare/setup/free is critical for use counts and DSP core refs. Trigger ordering differs between IPC versions and platform DMA behavior. This snapshot shows a duplicated conditional in stream-free code, which is a source-quality/build signal to verify.

## Test/Build Signals
Validate PCM open/hw_params/prepare/start/stop/hw_free/close, repeated hw_params, xrun recovery, suspend-ignored streams, DSPless mode, HDMI name fixup, page-table creation, and topology load in component probe.
