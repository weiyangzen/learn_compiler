# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_cq.c

## Purpose
`rxe_cq.c` implements RXE completion queue allocation, resizing, posting, notification, and cleanup helpers.

## Important APIs/Data Structures
Public functions are `rxe_cq_from_init`, `rxe_cq_resize_queue`, `rxe_cq_post`, and `rxe_cq_cleanup`. Key structures are `struct rxe_cq`, `struct rxe_queue`, `struct rxe_cqe`, `struct ib_wc`, `struct ib_uverbs_wc`, and mmap response structures.

## Control Flow
CQ creation initializes a client-facing queue sized for `struct rxe_cqe`, creates mmap metadata for userspace when needed, sets `is_user`, initializes `cq_lock`, and records the CQE count. Resize delegates to `rxe_queue_resize` under the CQ lock and updates `ibcq.cqe` on success. Posting locks the CQ, checks for queue full, copies the CQE into producer space, advances the producer, and invokes the completion handler when notification settings match. CQ-full posts an `IB_EVENT_CQ_ERR` event when an event handler exists.

## Dependencies
The file depends on RXE queue helpers, mmap helper `do_mmap_info`, RDMA event types, spinlocks, and RXE logging.

## Integration Points
Completion generation in requester/completer/responder paths calls `rxe_cq_post`. Verbs code outside this file calls creation/resizing cleanup hooks. User CQ buffers are exposed through RXE mmap support.

## Risks
Queue-full handling returns `-EBUSY` and can affect flush/completion reliability. Notification flags are consumed under the lock and must match RDMA CQ semantics. User/kernel CQE layout is handled by the caller constructing `rxe_cqe`, so mismatches can surface here as copied wrong data.

## Test/Build Signals
Signals include CQ create/destroy, user mmap CQ creation, resize with outstanding completions, post and poll tests, notification tests for `IB_CQ_NEXT_COMP` and solicited completions, and CQ overflow event delivery.
