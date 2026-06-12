# Research: sources/linux/include/linux/timerqueue_types.h

## Purpose
Defines storage types for timer queues and linked timer queues.

## Important APIs/Data Structures
`struct timerqueue_node` stores an rb node and `ktime_t expires`. `struct timerqueue_head` stores a cached rb root. Linked variants use `struct rb_node_linked` and `struct rb_root_linked` in `timerqueue_linked_node` and `timerqueue_linked_head`.

## Control Flow
This header only declares data layout. `timerqueue.h` provides initialization, add, delete, and iteration behavior.

## Dependencies
The header includes rbtree types and kernel time/types declarations.

## Integration Points
Timerqueue users embed nodes in timer objects and heads in queue owner structures.

## Risks
Directly manipulating rb fields bypasses queue invariants. `expires` must be set before insertion.

## Test/Build Signals
Compile timerqueue users. Runtime behavior is validated through `timerqueue.h` operations and hrtimer-style queue tests.
