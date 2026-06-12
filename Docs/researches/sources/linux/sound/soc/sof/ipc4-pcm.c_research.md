# Research: sources/linux/sound/soc/sof/ipc4-pcm.c

## Purpose
`ipc4-pcm.c` implements IPC4 PCM operations: pipeline state transitions for ALSA triggers, ChainDMA control, DAI link hw-params fixups, per-PCM setup/free, pointer calculation, and playback delay reporting from firmware register windows.

## Important APIs/data structures
- Exports `ipc4_pcm_ops`, a `struct sof_ipc_pcm_ops` implementation.
- Exports `sof_ipc4_set_pipeline_state()` for single pipeline state changes.
- `struct sof_ipc4_timestamp_info` links host and DAI copiers to firmware stream/LLP offsets and stores calculated delay.
- `struct sof_ipc4_pcm_stream_priv` stores timestamp support and ChainDMA allocation state.
- Uses `struct ipc4_pipeline_set_state_data` for multi-pipeline state IPC payloads.
- Uses `struct sof_ipc4_pipeline`, `sof_ipc4_copier`, and `sof_ipc4_fw_registers` from IPC4 topology/register headers.

## Control flow
- ALSA trigger commands are mapped by `sof_ipc4_pcm_trigger()` to IPC4 pipeline states: start/resume/pause-release to RUNNING, pause/stop/suspend to PAUSED.
- `sof_ipc4_trigger_pipelines()` builds an ordered trigger list from the PCM pipeline list, honoring `skip_during_fe_trigger`, shared-pipeline reference counts, and priority ordering. It sends an intermediate PAUSED transition where required, then final RUNNING/RESET state, updating software pipeline state and counts after successful IPCs.
- `sof_ipc4_set_multi_pipeline_state()` sends either a single-pipeline IPC or one multi-pipeline IPC with `SOF_IPC4_GLB_PIPE_STATE_EXT_MULTI`.
- ChainDMA paths bypass normal pipeline triggers: `sof_ipc4_chain_dma_trigger()` composes host/link IDs, optional FIFO size, allocation bit, and enable bit into `SOF_IPC4_GLB_CHAIN_DMA`.
- `sof_ipc4_pcm_dai_link_fixup()` constrains BE rate, channels, and format from DAI copier formats and selects SSP hardware config when needed.
- `sof_ipc4_pcm_setup()` allocates per-stream pipeline arrays and optional playback timestamp state after checking firmware-register ABI and host byte-counter support.
- `sof_ipc4_pcm_hw_params()` initializes timestamp lookup, and `sof_ipc4_build_time_info()` locates host/DAI copiers plus GPDMA, SoundWire, or EVAD LLP slots.
- `sof_ipc4_pcm_pointer()` lazily reads stream start/end offsets, combines host byte counter and DAI/LLP frame counter, adjusts for stream-start offset and sample-rate conversion, stores delay, and returns wrapped PCM pointer.
- `sof_ipc4_pcm_delay()` returns the delay most recently calculated by pointer.

## Dependencies
- Depends on ALSA PCM params, SOF PCM/DAI/widget lists, SOF platform byte-counter callbacks, mailbox read helpers, IPC no-reply messaging, and IPC4 register/topology layouts.
- Requires `ipc4_data->max_num_pipelines`, `num_playback_streams`, and `num_capture_streams` from firmware configuration.
- Depends on topology-created copier/pipeline private data and DAI link hardware configuration.

## Integration points
- Registered through `ipc4_pcm_ops`, used by SOF PCM component callbacks.
- Works with topology code that populates `spcm->stream[].pipeline_list` and copier private data.
- Uses firmware register ABI from `ipc4-fw-reg.h` for timestamp and delay support.
- ChainDMA support coordinates with topology pipeline flags and DAI/host config operations.

## Risks
- Pipeline trigger ordering and reference counts are subtle for shared pipelines, pause/resume, and reset after suspend.
- ChainDMA requires every pipeline in the path to set `use_chain_dma`; mixed paths fail.
- Delay reporting depends on firmware register ABI, valid stream offsets, correct LLP node matching, host byte counters, and rate conversion between DAI and host copiers.
- DAI link fixups assume topology copier format lists are coherent; multi-format DAIs without a unique BE rate/channel can fail hw_params.
- In the inspected source, duplicate lines appear in state update and timestamp scanning areas; compile verification is important.

## Test/build signals
- Build should include IPC4 PCM ops and all referenced SOF/ALSA callbacks.
- Runtime tests should exercise start, pause, resume, stop, suspend/hw_free, shared-pipeline playback, and firmware-crash reset behavior.
- Validate DAI link fixups for SSP, single-format DAIs, multi-format DAIs with SRC/channel conversion, and ChainDMA bypass.
- Pointer/delay tests should verify monotonic pointer wrapping, invalid stream-position fallback, LLP slot discovery, host-accessible DAI counter fallback, and rate-converted delay.
