# Research: sources/linux/sound/soc/sof/ipc3-pcm.c

## Purpose
This file implements IPC3 PCM stream operations and DAI link hardware-parameter fixups. It translates ALSA PCM lifecycle events into IPC3 stream messages and constrains BE DAI parameters from topology data.

## Important APIs/data structures
The exported ops object is `ipc3_pcm_ops`. Important callbacks are `sof_ipc3_pcm_hw_params()`, `sof_ipc3_pcm_hw_free()`, `sof_ipc3_pcm_trigger()`, and `sof_ipc3_pcm_dai_link_fixup()`. It uses `struct sof_ipc_pcm_params`, `struct sof_ipc_pcm_params_reply`, `struct sof_ipc_stream`, `struct snd_sof_pcm`, `struct snd_sof_dai`, and `struct sof_dai_private_data`.

## Control flow
`hw_params` finds the SOF PCM, fills buffer page count, DMA address, size, direction, sample format, rate, channel count, host period bytes, stream tag, optional physical address, and position-update policy, then sends `SOF_IPC_STREAM_PCM_PARAMS` and stores the returned position offset. `hw_free` sends `PCM_FREE` only if the stream was prepared. `trigger` maps ALSA start/stop/pause/suspend commands to IPC3 stream trigger commands. DAI link fixup reads topology DAI data, constrains formats/rates/channels by DAI type, adjusts trigger ordering for HDA and AMD SoundWire, and selects SSP config matching requested PCM rate when possible.

## Dependencies
The file depends on ALSA PCM params, SOF audio/PCM/DAI lookup helpers, IPC3 private declarations, generic IPC transmit helpers, and platform stream parameters from the SOF core.

## Integration points
`ipc3_ops.pcm` points to this ops table. The SOF component PCM callbacks invoke these functions during ALSA stream setup, trigger, free, and DPCM BE fixup. Returned position offsets integrate with stream position reporting.

## Risks
Unsupported PCM formats return `-EINVAL`; topology and userspace constraints must agree. Older firmware ABI handling for no-position updates changes `host_period_bytes`, so ABI checks are important. DAI link fixup covers many platform DAI types; missing private data or unsupported DAI type can prevent stream setup.

## Test/build signals
Build signals include IPC3 PCM ops linkage and ALSA PCM params availability. Runtime signals include successful `STREAM_PCM_PARAMS` replies, valid stream data offset, start/stop/pause trigger IPCs, `PCM_FREE` during teardown, and BE links constrained to topology-defined rate/channel/format values.
