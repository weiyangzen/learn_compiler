# Research: sources/llvm-project/libc/src/__support/freelist.h

## Purpose
Declares `FreeList`, a circular linked FIFO list for free heap blocks of equal size.

## Important APIs/Data Structures
- `FreeList::Node` stores prev/next links and can recover its containing `Block` and size.
- `empty`, `size`, `begin`, `front`, `push(Block *)`, `push(Node *)`, `pop`, and `remove` form the list API.
- The block-push overload constructs a `Node` in the block's usable space.

## Control Flow
- The list head is `begin_`; the tail is `begin_->prev` because the list is circular.
- The block-push path asserts the block is free and large enough for a free-list node.

## Dependencies
- Depends on allocator `block.h` for block metadata and `from_usable_space` conversion.
- Uses placement new and libc assertions supplied by included allocator support.

## Integration Points
- Provides small-bin storage for `FreeStore` and a base node for `FreeTrie::Node`.
- FIFO reuse strategy is intended to improve coalescing opportunities and reduce fragmentation.

## Risks
- Intrusive storage means freeing or reusing a block corrupts the list if it is still linked.
- `size()` and `front()` assume non-empty lists and rely on assertions/caller discipline.

## Test/Build Signals
- Tests should verify same-size enforcement, intrusive node recovery, and FIFO ordering.
- Allocator integration tests should validate coalescing behavior under repeated allocate/free cycles.
