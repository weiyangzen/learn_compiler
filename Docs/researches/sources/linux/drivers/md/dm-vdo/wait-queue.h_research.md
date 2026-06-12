# Research: sources/linux/drivers/md/dm-vdo/wait-queue.h

## Purpose
`wait-queue.h` defines VDO's custom waiter and wait queue abstraction. It documents the circular singly linked tail-pointer representation and declares queue manipulation and notification APIs.

## Important APIs/Data Structures
- `struct vdo_wait_queue` stores `last_waiter` as the tail of the circular list and a `length` counter.
- `struct vdo_waiter` stores `next_waiter` and an optional waiter-specific callback.
- `vdo_waiter_callback_fn` resumes a waiter with caller context; `vdo_waiter_match_fn` selects waiters during filtering.
- Inline helpers `vdo_waiter_is_waiting()`, `vdo_waitq_init()`, `vdo_waitq_has_waiters()`, and `vdo_waitq_num_waiters()` expose basic queue state.
- Declared operations cover enqueue, dequeue, notify one/all, transfer all, peek first, and dequeue matching waiters.

## Control Flow
Clients initialize a queue with `vdo_waitq_init()`, initialize waiters with `next_waiter == NULL`, enqueue waiters while a resource or condition is unavailable, and later notify or dequeue waiters when progress is possible. The tail pointer gives O(1) enqueue and dequeue from the oldest entry because the tail's next pointer is the head.

## Dependencies
The header only requires Linux compiler and type definitions. It is deliberately small so VDO components can embed waiters without pulling in scheduler wait queues or locking primitives.

## Integration Points
`vio.c` uses this API for VIO pool waiters, and other VDO resource managers can use it for cooperative scheduling. The callback signatures match VDO's continuation style, where a waiter is resumed by invoking a small function with a context pointer.

## Risks
The abstraction does not provide locking, wakeups, priorities, or timeout semantics. Callers must serialize access, usually by running on the owning VDO thread. Waiters need a clear lifecycle because `next_waiter != NULL` is both list linkage and the waiting-state marker. A missing callback can crash during notification.

## Test/Build Signals
This header is exercised by all VDO wait queue users during `CONFIG_DM_VDO` builds. Behavioral signals include stable FIFO ordering, correct length counts, successful queue transfer/filtering, and no double-enqueue assertions under resource pressure.
