# Research: sources/linux/include/rdma/rdmavt_cq.h

## Purpose
This header defines rdmavt completion queue structures and helpers, including kernel/user queue storage and memory-ordering macros for mmaped CQ indices.

## Important APIs/Data Structures
Important constants/macros are `RVT_CQ_NONE`, `RDMA_READ_UAPI_ATOMIC`, and `RDMA_WRITE_UAPI_ATOMIC`. `struct rvt_k_cq_wc` stores kernel CQ head/tail and an inline `ib_wc` queue. `struct rvt_cq` wraps `struct ib_cq` with work scheduling, locking, notification state, CPU vector, queue pointers, mmap info, and kernel queue storage. APIs include `ibcq_to_rvtcq` and `rvt_cq_enter`.

## Control Flow
Producers call `rvt_cq_enter` to append completions and trigger notification logic. Consumers poll through the verbs CQ path. User-mapped queues use acquire/release macros for head/tail visibility across kernel and userspace.

## Dependencies
It depends on Linux kthreads/work structs, `rdma/ib_user_verbs.h`, `rdma/ib_verbs.h`, and `rdma/rvt-abi.h`.

## Integration Points
`rvt_cq` is the rdmavt implementation backing generic `ib_cq` operations. It integrates with rdmavt device state, mmap info, completion-vector CPU selection, and user ABI queue formats.

## Risks
CQ head/tail ordering is concurrency sensitive, especially when userspace maps the queue. Notification state (`notify`, `triggered`, `cq_full`) must be updated under the lock consistently or completions/events can be lost. Queue overflow handling must preserve CQ error semantics.

## Test/Build Signals
Signals include rdmavt provider builds, CQ create/destroy/poll tests, user mmaped CQ polling, notification arming and missed-event behavior, CQ-full/error paths, and memory-ordering stress with producer/consumer concurrency.
