# Research: sources/linux/net/sctp/stream.c

## Purpose
`stream.c` owns SCTP stream array lifetime, stream scheduler extension migration, and RFC stream reconfiguration handling for reset/add-stream/TSN-reset requests and responses. It is the association-level bridge between socket requests, RE-CONFIG chunks, stream sequence counters, and ULP notifications.

## Important APIs/Data Structures
Key exported entry points are `sctp_stream_init`, `sctp_stream_init_ext`, `sctp_stream_free`, `sctp_stream_clear`, `sctp_stream_update`, `sctp_send_reset_streams`, `sctp_send_reset_assoc`, `sctp_send_add_streams`, and the `sctp_process_strreset_*` handlers. Core data is `struct sctp_stream`, `struct sctp_stream_out`, `struct sctp_stream_in`, scheduler-owned `struct sctp_stream_out_ext`, and association fields such as `strreset_chunk`, `strreset_outstanding`, `strreset_inseq`, `strreset_outseq`, and `strreset_result`.

## Control Flow
Stream initialization preallocates genradix-backed inbound/outbound arrays, selects DATA vs I-DATA interleave ops, and initializes outbound stream state. Resizing first unschedules all scheduler state, migrates or frees per-stream extensions, removes queued chunks for removed outbound streams, then reschedules queued data. User-triggered reconfiguration validates peer capabilities, local enable flags, outstanding requests, stream IDs, chunk size limits, and outbound queue emptiness before building RE-CONFIG chunks. Inbound RE-CONFIG processing validates request sequence windows, detects duplicates, updates stream counters or TSN maps, emits notifications, and replies with status chunks. Response processing matches the outstanding param by response sequence, restores stream state, applies resets/add-stream results, clears timers/references when all outstanding operations finish, and returns no response chunk.

## Dependencies
The file depends on SCTP chunk factories (`sctp_make_strreset_*`), state-machine primitive `sctp_primitive_RECONF`, TSN map helpers, outqueue cleanup, transport reconf timers, ULP event builders, and the stream scheduler ops in `stream_sched.h`.

## Integration Points
Socket options and SCTP state-machine code call the send helpers. RE-CONFIG chunk verification/dispatch calls the process helpers. `stream_interleave.c` is selected through `sctp_stream_interleave_init`. Scheduler files consume stream extension migration guarantees.

## Risks
Correctness depends on preserving stream-extension ownership during resize and never losing queued chunks silently. RE-CONFIG duplicate handling and `strreset_outstanding` accounting are delicate because timer references and saved chunks are released only after all paired params complete. Add-stream failure can leave larger genradix allocation with count rollback expectations.

## Test/Build Signals
Build requires SCTP core headers and scheduler ops. Useful runtime signals are stream reset/add-stream socket API tests, RE-CONFIG interop, duplicate/retransmitted response tests, TSN reset tests, and KASAN/KMSAN coverage for resize and failure paths.
