# Research: sources/linux/include/linux/timerqueue.h

## Purpose
Declares red-black-tree based timer queue helpers for ordering timers by `ktime_t` expiry.

## Important APIs/Data Structures
APIs include `timerqueue_add()`, `timerqueue_del()`, `timerqueue_iterate_next()`, `timerqueue_getnext()`, node/head initialization, queued checks, and linked-node variants using `timerqueue_linked_*()` helpers.

## Control Flow
Users initialize a queue head and nodes, add nodes ordered by expiry, inspect the leftmost node as the earliest timer, iterate or delete nodes, and clear node state when reusing it.

## Dependencies
The header depends on rbtree helpers and `timerqueue_types.h`. Linked variants rely on linked rbtree node APIs.

## Integration Points
High-resolution timers and other ordered timeout users can use timer queues to efficiently find the next expiry.

## Risks
Nodes must not be added twice without deletion. Expiry ordering depends on initialized `expires` values. Callers are responsible for external locking.

## Test/Build Signals
Tests should insert/delete multiple expiry values, verify leftmost updates, queued-state checks, iteration order, linked-node traversal, and duplicate-add prevention in consumers.
