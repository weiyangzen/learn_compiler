# Research: sources/linux/sound/soc/intel/atom/sst/sst_stream.c

## Purpose
This file implements firmware stream allocation, reallocation after resume, start, byte-stream command forwarding, pause/resume, drop, drain, and free operations for Merrifield-style SST streams.

## Important APIs/Data Structures
- `sst_alloc_stream_mrfld()` converts `snd_sst_params` into cached `snd_sst_alloc_mrfld` data and assigns pipe/task/channel/timestamp metadata.
- `sst_realloc_stream()` sends `IPC_IA_ALLOC_STREAM_MRFLD` and interprets `snd_sst_alloc_response`.
- `sst_start_stream()`, `sst_pause_stream()`, `sst_resume_stream()`, `sst_drop_stream()`, `sst_drain_stream()`, and `sst_free_stream()` send the corresponding firmware commands.
- `sst_send_byte_stream_mrfld()` forwards arbitrary control byte streams from ASoC controls and optionally waits for replies.

## Control Flow
Allocation validates the requested stream ID, stores firmware allocation parameters, fills a default channel map, records pipe/task/channel state, computes timestamp mailbox address, and calls `sst_realloc_stream()`. Start requires `STREAM_RUNNING` state and posts a start command. Pause/resume/drop/drain validate stream state and post blocked or non-blocked IPCs as appropriate. Free marks the stream uninitialized, sends firmware free, and cleans local state. Generic byte-stream sends create a large IPC, allocate a private ID, copy control bytes into the mailbox payload, optionally wait for a response, and copy GET responses back.

## Dependencies
The file depends on SST IPC constants and stream structs from `sst-mfld-dsp.h`, core state and helpers from `sst.h`, and message posting/wait helpers from `sst_pvt.c`.

## Integration Points
`sst_drv_interface.c` invokes these functions through PCM and compress operation wrappers. `sst.c` calls `sst_realloc_stream()` during resume when streams are lost on suspend. `sst-atom-controls.c` sends routing/control commands through `sst_send_byte_stream_mrfld()`.

## Risks
Stream state transitions are strict and can return `-EBADRQC` if callers issue operations in unexpected order. `sst_resume_stream()` contains special resume-status handling that must align with suspend cleanup in `sst.c`. `sst_send_byte_stream_mrfld()` trusts `bytes->len` after earlier control-layer length checks. Firmware `SST_ERR_STREAM_IN_USE` triggers a cleanup free, which can affect recovery semantics.

## Test/Build Signals
Runtime signals include successful stream allocation replies, start/pause/resume/drop/drain/free IPCs, period elapsed events for active streams, successful resume stream reallocation, and no invalid stream ID or bad request logs.
