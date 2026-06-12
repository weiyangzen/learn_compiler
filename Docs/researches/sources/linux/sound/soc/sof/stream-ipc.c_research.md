# Research: sources/linux/sound/soc/sof/stream-ipc.c

## Purpose
This file implements generic mailbox-based SOF stream IPC data helpers and PCM stream private-data allocation.

## Important APIs/Data Structures
`struct sof_stream` stores a stream position mailbox offset for PCM streams. Exported APIs are `sof_ipc_msg_data`, `sof_set_stream_data_offset`, `sof_stream_pcm_open`, and `sof_stream_pcm_close`. Compressed streams use `struct sof_compr_stream` from SOF audio code.

## Control Flow
`sof_ipc_msg_data` reads data from the DSP mailbox when no stream-position box exists or no stream is supplied. Otherwise it resolves the stored position offset from PCM or compressed stream runtime private data and reads from that mailbox address. `sof_set_stream_data_offset` validates alignment and range, adds the stream box base offset, and stores it in the active stream private data. PCM open allocates `sof_stream`, assigns runtime private data, and applies period constraints; close clears and frees it.

## Dependencies
It depends on SOF mailbox ops, PCM/compressed stream runtime data, ALSA PCM constraints, and SOF audio structures.

## Integration Points
PCM/compressed IPC position updates use these helpers to locate firmware-written `sof_ipc_stream_posn` records.

## Risks
If a stream is closed while IPC data is read, the helper returns `-ESTRPIPE`. Offset validation is tied to `struct sof_ipc_stream_posn` alignment and stream-box size.

## Test/Build Signals
Runtime tests should cover PCM and compressed streams, stream close races, invalid offsets, and mailbox fallback when no stream-position mailbox is configured.
