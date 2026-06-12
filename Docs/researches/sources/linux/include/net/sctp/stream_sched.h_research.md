# Research: sources/linux/include/net/sctp/stream_sched.h

## Purpose
This header defines the pluggable SCTP stream scheduler interface and scheduler management APIs.

## Important APIs/data structures
- `struct sctp_sched_ops` provides per-stream property get/set, scheduler initialization, per-SID init/free, enqueue/dequeue, dequeue completion, and schedule/unschedule-all hooks.
- APIs include `sctp_sched_set_sched()`, `sctp_sched_get_sched()`, `sctp_sched_set_value()`, `sctp_sched_get_value()`, `sctp_sched_dequeue_done()`, `sctp_sched_dequeue_common()`, `sctp_sched_init_sid()`, and `sctp_sched_ops_from_stream()`.
- Registration/init functions include `sctp_sched_ops_register()` and initializers for priority, round-robin, fair-capacity, and weighted-fair-queue schedulers.

## Control flow
Outgoing SCTP data messages enter the association outqueue and are delegated to the active scheduler's `enqueue()` and `dequeue()` callbacks. After a chunk fits into a packet, `dequeue_done()` lets the scheduler update state. Scheduler changes and per-stream values are routed through the public setter/getter APIs.

## Dependencies
The header references `struct sctp_stream`, `sctp_association`, `sctp_outq`, `sctp_datamsg`, `sctp_chunk`, `enum sctp_sched_type`, and allocation flags.

## Integration points
It integrates with `struct sctp_outq` through its `sched` pointer, stream extension fields in `structs.h`, SCTP socket options for scheduler configuration, and module initialization through `sctp_sched_ops_init()` declared in `sctp.h`.

## Risks
Schedulers must maintain per-stream extension state consistently across stream additions, removals, and association teardown. Dequeue callbacks must interact correctly with packet size decisions and retransmission paths. Scheduler type registration must be complete before associations select a scheduler.

## Test/build signals
Runtime signals include sending across multiple streams with each scheduler, changing scheduler type and stream values, stream add/reset operations, and retransmission while scheduled chunks are pending.
