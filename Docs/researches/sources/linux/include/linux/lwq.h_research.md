# Research: sources/linux/include/linux/lwq.h

## Purpose
Defines a lightweight single-linked queue built on `llist`, optimized for lockless enqueue from any context and locked dequeue from process context.

## Important APIs/Data Structures
`struct lwq_node` wraps an `llist_node`. `struct lwq` contains a spinlock, a `ready` detached list, and a lockless `new` list for enqueues. APIs include `lwq_init`, `lwq_empty`, `lwq_dequeue`, `lwq_dequeue_all`, `lwq_for_each_safe`, `lwq_enqueue`, and `lwq_enqueue_batch`.

## Control Flow
Enqueue appends to the lockless `new` list and returns whether a wakeup may be needed. Dequeue paths, implemented externally for some helpers, move new items into ready order under a spinlock and return oldest entries one at a time or as a detached list.

## Dependencies
Includes container helpers, spinlocks, and `llist.h`. Uses acquire barriers to order enqueue/dequeue and sleep/wakeup checks.

## Integration Points
Suitable for IRQ/BH producers feeding process-context workers. It builds directly on llist primitives from this work item.

## Risks
Dequeues must occur in one context class because they take a spinlock. The empty check is only meaningful with its documented acquire ordering and wakeup protocol. Batch enqueue reverses order to preserve FIFO semantics.

## Test/Build Signals
Concurrency tests should cover lockless IRQ-like enqueues, process-context dequeues, wakeup decisions, batch ordering, and safe iteration over detached queues.
