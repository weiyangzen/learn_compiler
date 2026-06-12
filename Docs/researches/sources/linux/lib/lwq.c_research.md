# Research: sources/linux/lib/lwq.c

## Purpose
This file implements the non-inline dequeue side of the light-weight queue (LWQ), a multi-context enqueue queue backed by lockless llist producers and spinlocked consumers.

## Important APIs/Data Structures
- `__lwq_dequeue(struct lwq *q)` removes one node, refreshing the ready list from newly enqueued llist nodes when needed.
- `lwq_dequeue_all(struct lwq *q)` removes all currently queued nodes in least-recently-enqueued order.
- Optional `CONFIG_LWQ_TEST` code defines `struct tnode`, `lwq_exercise()`, and `lwq_test()` for a basic threaded exercise.
- The queue uses `q->new` for lockless producer pushes and `q->ready` for consumer-ordered staging.

## Control Flow
- Single dequeue first checks `lwq_empty()`, takes the queue spinlock, uses `q->ready` if present, otherwise reverses all nodes from `q->new` into FIFO order and advances `ready`.
- A release store temporarily marks `ready` non-null while transferring nodes so observers do not see a false empty state.
- Dequeue-all takes both ready and new lists under lock, then appends reversed new nodes after the existing ready chain.
- The optional test starts worker kthreads, enqueues nodes, stops workers, exercises safe iteration deletion, and drains the queue.

## Dependencies
- Includes RCU update and `<linux/lwq.h>` for normal code.
- Optional test code depends on module, slab, wait-bit, kthread, and delay helpers.
- Uses llist helpers from `llist.c` and spinlocks embedded in `struct lwq`.

## Integration Points
- Used by code that enqueues from IRQ/BH or other contexts and drains one item at a time from dedicated workers.
- Integrates with `wait_var_event()`/`wake_up_var()` patterns in the optional selftest and likely in users.

## Risks
- The queue relies on careful empty-state ordering; changing release/acquire behavior can lose wakeups.
- Consumers are serialized with the spinlock, but callers must still understand ownership of returned node chains.
- The optional test is not exhaustive for all producer/consumer races.

## Test/Build Signals
- Build signal: `__lwq_dequeue` and `lwq_dequeue_all` export cleanly; optional `CONFIG_LWQ_TEST` module init compiles.
- Runtime signal: the optional LWQ test drains all nodes, preserves intended ordering, and does not hang worker threads.
