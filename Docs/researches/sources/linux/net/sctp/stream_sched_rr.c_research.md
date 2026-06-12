# Research: sources/linux/net/sctp/stream_sched_rr.c

## Purpose
`stream_sched_rr.c` implements SCTP round-robin stream scheduling. It provides equal service among active outbound streams while respecting common SCTP message-continuation constraints for peers without stream interleaving.

## Important APIs/Data Structures
The registered ops table is `sctp_sched_rr`, installed by `sctp_sched_ops_rr_init`. Global scheduler state is `stream->rr_list` and `stream->rr_next`; per-stream state is `struct sctp_stream_out_ext::rr_list`. Set/get operations are no-ops because round-robin has no per-stream tunable.

## Control Flow
Initialization creates the global list and clears the next pointer. Each stream extension initializes an empty `rr_list`. Enqueue adds the stream to the tail of the active list if not already scheduled and seeds `rr_next` if the list was empty. Dequeue returns the first chunk from either the pinned current stream or `rr_next`, then removes common outqueue links. Completion advances `rr_next` and unschedules a stream whose per-stream outq has become empty.

## Dependencies
It depends on Linux list handling, common scheduler helpers, SCTP datamsg chunk lists, and the outbound stream extension allocated by `sctp_stream_init_ext`.

## Integration Points
The common scheduler registry exposes RR through `SCTP_SS_RR`. The outqueue calls the scheduler for outbound chunk selection. Stream resizing and scheduler switching call `sched_all` and `unsched_all` to rebuild or clear the active list from `out_chunk_list`.

## Risks
`sctp_sched_rr_unsched` advances `rr_next` before deleting the current node; this assumes the list has another valid node or will be cleared immediately after. Empty-list transitions must reset `rr_next` to avoid stale pointers. Duplicate scheduling protection depends on initialized empty list heads.

## Test/Build Signals
Tests should verify equal stream rotation, empty queue behavior, single-stream operation, scheduler switch with queued data, stream shrink unscheduling, and fragmented message handling when `stream->out_curr` is set by the common layer.
