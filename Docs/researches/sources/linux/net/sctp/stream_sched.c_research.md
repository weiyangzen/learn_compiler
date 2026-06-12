# Research: sources/linux/net/sctp/stream_sched.c

## Purpose
`stream_sched.c` defines the SCTP stream scheduler registry, the default FCFS scheduler, common dequeue helpers, and public scheduler selection/value APIs. It centralizes the `struct sctp_sched_ops` contract used by all SCTP outbound stream schedulers.

## Important APIs/Data Structures
The scheduler registry is `sctp_sched_ops[SCTP_SS_MAX + 1]`, populated by `sctp_sched_ops_init`. External APIs include `sctp_sched_set_sched`, `sctp_sched_get_sched`, `sctp_sched_set_value`, `sctp_sched_get_value`, `sctp_sched_dequeue_done`, `sctp_sched_dequeue_common`, `sctp_sched_init_sid`, and `sctp_sched_ops_from_stream`. The FCFS implementation provides no-op set/get/init hooks and dequeues directly from `out_chunk_list` or the current stream continuation.

## Control Flow
At initialization, FCFS, priority, round-robin, fair-capacity, and weighted-fair-queue schedulers register their operation tables. Changing scheduler first unschedules and frees scheduler-specific per-stream state, installs the new ops, initializes existing stream extensions, and re-enqueues already queued datamsgs. On failure it frees partial state and falls back to FCFS. Dequeue completion preserves message atomicity when the peer lacks interleaving: if a datamsg has more fragments, `stream.out_curr` pins the current stream until the message finishes; otherwise scheduler-specific `dequeue_done` runs.

## Dependencies
It depends on SCTP outqueue/datamsg/chunk lists, `struct sctp_stream_out_ext`, scheduler-specific init functions from sibling files, and `sctp_stream_init_ext` for lazy per-stream extension creation.

## Integration Points
The SCTP outqueue calls scheduler enqueue/dequeue hooks. Socket options for stream schedulers call the set/get scheduler and value APIs. `stream.c` calls scheduler unschedule/schedule hooks during stream resize and cleanup.

## Risks
Scheduler switches must preserve already queued data and per-stream extension initialization. The fallback path assumes FCFS is always registered and safe. `out_curr` handling is critical for non-interleaving peers because switching streams mid-message could violate DATA fragmentation ordering.

## Test/Build Signals
Build signals include successful linkage with all scheduler init functions. Behavioral tests should switch schedulers with queued data, set invalid stream IDs, verify FCFS FIFO behavior, and verify non-interleaved fragmented messages remain contiguous.
