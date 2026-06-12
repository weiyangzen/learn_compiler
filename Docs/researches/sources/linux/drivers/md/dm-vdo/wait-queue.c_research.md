# Research: sources/linux/drivers/md/dm-vdo/wait-queue.c

## Purpose
`wait-queue.c` implements VDO's lightweight circular singly linked wait queue. It provides constant-time enqueue/dequeue, whole-queue transfer, notification of one or all waiters, and filtering of matching waiters without using Linux's full wait queue infrastructure.

## Important APIs/Data Structures
- `vdo_waitq_enqueue_waiter()` appends a non-waiting `struct vdo_waiter` to the tail.
- `vdo_waitq_transfer_all_waiters()` splices all waiters from one queue to another and reinitializes the source.
- `vdo_waitq_notify_all_waiters()` drains a snapshot of the queue and invokes either a supplied callback or each waiter callback.
- `vdo_waitq_get_first_waiter()` returns the oldest waiter without removing it.
- `vdo_waitq_dequeue_matching_waiters()` partitions waiters into matched and unmatched queues using a predicate.
- `vdo_waitq_dequeue_waiter()` removes the oldest waiter and clears its `next_waiter` marker.
- `vdo_waitq_notify_next_waiter()` removes and resumes one waiter.

## Control Flow
The queue stores only a tail pointer. Enqueue self-links the first waiter or splices a new waiter after the current tail's head link. Dequeue reads `last_waiter->next_waiter` as the head, handles singleton and multi-entry cases, clears the removed waiter's link, and decrements length. Notification always removes before invoking callbacks, preventing callbacks from corrupting the active iteration. Matching first transfers to a temporary queue and then enqueues each waiter into the matched output queue or back to the original queue.

## Dependencies
The implementation depends on `wait-queue.h`, Linux device-mapper headers for kernel context, VDO assertion helpers, and status codes. It intentionally avoids Linux `wait_queue_head_t`, locks, timers, and priorities.

## Integration Points
The queue is used by VDO resource managers such as `vio_pool` to park logical waiters until a resource is available. Any VDO subsystem with cooperative, thread-affine scheduling can embed `struct vdo_waiter` and use this queue to resume work through callbacks.

## Risks
The queue is not internally locked and is safe only under VDO's thread-affinity discipline. A waiter may be on at most one queue; enqueueing an already linked waiter triggers `BUG_ON()`. Callback selection in `vdo_waitq_notify_next_waiter()` assumes either the supplied callback or the waiter's callback is valid. Length accounting must remain synchronized with link operations because callers use it as queue state.

## Test/Build Signals
Built into `dm-vdo.o` with `CONFIG_DM_VDO`. Useful tests include empty/singleton/multi-entry enqueue-dequeue, transfer into empty and non-empty queues, callback requeue during notify-all, matching partition order, and assertions that dequeued waiters report `!vdo_waiter_is_waiting()`.
