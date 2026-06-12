# Research: sources/linux/net/sctp/stream_sched_prio.c

## Purpose
`stream_sched_prio.c` implements the SCTP priority stream scheduler. It groups streams by priority value and schedules lower numeric priority groups first, with round-robin service among active streams within the same priority.

## Important APIs/Data Structures
The registered ops table is `sctp_sched_prio`, registered by `sctp_sched_ops_prio_init`. Shared priority groups are `struct sctp_stream_priorities`, containing `prio_sched` for the global sorted priority list, `active` for streams at that priority, `next` for round-robin position, `prio`, and `users`. Per-stream state references a `prio_head` and contains a `prio_list` node.

## Control Flow
Per-stream initialization creates its list node and assigns default priority 0, allocating or reusing a priority head. Setting priority obtains the new shared head, unschedules the stream if active, updates the pointer, reschedules if needed, and drops the old head reference. Enqueue schedules the datamsg's stream into its priority group. Dequeue chooses `stream->out_curr` when required, otherwise the first scheduled priority and that priority's `next` stream. Completion advances the priority group's round-robin pointer and unschedules the stream when its stream queue becomes empty.

## Dependencies
It relies on common scheduler helpers, SCTP stream extension allocation, Linux list APIs, and the stream scheduler switch code to call `free_sid`, `sched_all`, and `unsched_all`.

## Integration Points
Applications select this scheduler and per-stream priority via SCTP scheduler socket options. The common scheduler layer invokes `set/get`, stream lifecycle callbacks, and enqueue/dequeue callbacks. `stream.c` relies on `unsched_all`/`sched_all` while resizing stream arrays.

## Risks
Priority head reference counting is manual; missing `head_put` can leak, while early free can leave streams with dangling `prio_head`. The scheduler assumes active priority groups remain sorted and `next` is always valid when a group is scheduled. Reprioritizing an active stream must preserve or intentionally reset round-robin placement.

## Test/Build Signals
Build requires `struct sctp_stream_priorities` fields declared in SCTP headers. Tests should cover default priority, priority changes with queued data, multiple streams sharing a priority, strict priority ordering, round-robin within equal priority, and scheduler teardown.
