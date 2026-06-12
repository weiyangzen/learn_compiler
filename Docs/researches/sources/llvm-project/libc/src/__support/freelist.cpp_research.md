# Research: sources/llvm-project/libc/src/__support/freelist.cpp

## Purpose
Implements the mutation operations for `FreeList`, a circular FIFO list of same-sized free heap blocks.

## Important APIs/Data Structures
- `FreeList::push(Node *node)` inserts a node at the back of the circular list.
- `FreeList::remove(Node *node)` unlinks an arbitrary node and updates the list head.

## Control Flow
- Push initializes a one-node self-referential ring when the list is empty.
- Push on a non-empty list asserts matching block outer size, then inserts immediately before `begin_`.
- Remove clears `begin_` for the only node; otherwise it relinks neighbors and advances the head when removing it.

## Dependencies
- Depends on `freelist.h` and the `Block` API included there.
- Uses `LIBC_ASSERT` through the header's included support stack.

## Integration Points
- Used by `FreeStore` for small block buckets and by `FreeTrie::Node` through inheritance.
- Placement nodes live inside free block usable space; the list does not own separate allocations.

## Risks
- List integrity depends on nodes only being present in one list and blocks staying free.
- Size mismatch assertions are debug-time only if assertions are disabled.

## Test/Build Signals
- Allocator tests should exercise push/remove/pop for empty, single-node, head-removal, and middle-removal cases.
- Sanitizer runs can detect corrupted next/prev links during heap stress tests.
