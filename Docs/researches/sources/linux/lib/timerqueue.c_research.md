# Research: sources/linux/lib/timerqueue.c

## Purpose
This file implements generic timer queues ordered by expiration time using cached red-black trees.

## Important APIs/Data Structures
The exported APIs are `timerqueue_add()`, `timerqueue_del()`, `timerqueue_iterate_next()`, and `timerqueue_linked_add()`. They operate on `struct timerqueue_head`, `struct timerqueue_node`, `struct timerqueue_linked_head`, and `struct timerqueue_linked_node`. Internal comparison helpers order nodes by their `expires` field.

## Control Flow
`timerqueue_add()` warns if the node is already linked, then inserts it with `rb_add_cached()` and returns whether it became the leftmost/earliest node. `timerqueue_del()` warns if the node is empty, erases it, clears the rb node, and returns whether the queue remains nonempty. `timerqueue_iterate_next()` wraps `rb_next()` to move to the next timer node. `timerqueue_linked_add()` performs the linked-node variant insertion through `rb_add_linked()`.

## Dependencies
The file depends on `linux/timerqueue.h`, rbtree helpers, `WARN_ON_ONCE()`, and export infrastructure.

## Integration Points
Timer subsystems and other ordered-expiration users call these helpers but must serialize access themselves; the source explicitly performs no locking.

## Risks
Adding already-linked nodes or deleting unlinked nodes indicates caller corruption and only warns. Equal expiration ordering depends on rbtree insertion behavior. Missing external locking can race tree mutation and iteration.

## Test/Build Signals
Build success verifies the timerqueue/rbtree types align. Runtime signals are correct earliest-node return values, stable rb-tree ordering, and absence of WARNs for well-formed add/delete sequences.
