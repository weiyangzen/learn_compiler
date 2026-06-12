# Research: sources/linux/lib/llist.c

## Purpose
This file implements non-inline helpers for Linux lockless null-terminated singly linked lists, mainly deletion and chain reversal operations.

## Important APIs/Data Structures
- `llist_del_first()` atomically removes and returns the current head node.
- `llist_del_first_this()` removes a specific node only if it is currently first.
- `llist_reverse_order()` reverses a detached llist chain.
- The API operates on `struct llist_head` and `struct llist_node`.

## Control Flow
- Deletion reads the head with acquire semantics, reads the next pointer, and uses `try_cmpxchg()` until the head is replaced or the list is observed empty/different.
- `llist_del_first_this()` follows the same CAS pattern but bails if the observed head is not the requested node.
- Reversal walks a detached chain, moving nodes to a new head one by one.
- Multiple producers can race with a single first-deleter under the documented constraints.

## Dependencies
- Includes kernel helpers, export, and `<linux/llist.h>`.
- Depends on architecture cmpxchg behavior and memory-ordering primitives used by llist operations.

## Integration Points
- Used by lockless queues and deferred work structures that need cheap multi-producer enqueue paths.
- `lwq.c` consumes `llist_reverse_order()` and llist deletion to build FIFO-like dequeue semantics.

## Risks
- `llist_del_first()` is not safe for multiple concurrent consumers without extra locking.
- NMI use requires architecture support for NMI-safe cmpxchg as documented in the file.
- Consumers must not reverse or traverse a chain still reachable by producers.

## Test/Build Signals
- Build signal: exported GPL llist helpers link for users such as LWQ.
- Runtime signal: concurrent producer tests maintain node integrity and expected newest/oldest ordering after reversal.
