# Research: sources/llvm-project/libc/src/__support/freelist_heap.h

## Purpose
Implements a simple free-list heap allocator over a byte region, with malloc/calloc/realloc/aligned_alloc style operations.

## Important APIs/Data Structures
- `FreeListHeap` provides `allocate`, `aligned_allocate`, `free`, `realloc`, `calloc`, and `region`.
- `FreeListHeapBuffer<BUFF_SIZE>` embeds a fixed byte buffer and exposes it as a heap.
- `IsPow2` validates alignment constraints; `freelist_heap` is declared as the global heap pointer.

## Control Flow
- The heap initializes lazily by creating an initial `Block`, sizing `FreeStore`, and inserting the region as one free block.
- Allocation computes a minimum block size, removes best fit, splits via `Block::allocate`, reinserts fragments, marks used, and returns usable space.
- Free validates the pointer, marks the block free, coalesces with adjacent free blocks, and reinserts the merged block.
- `realloc` preserves old data through `inline_memcpy`; `calloc` checks multiplication overflow and zeroes with `inline_memset`.

## Dependencies
- Depends on allocator `block.h`, `freestore.h`, libc optional/span/byte support, assertions, math extras, and inline memory utilities.
- Uses external linker symbols `_end` and `__llvm_libc_heap_limit` for the default region constructor.

## Integration Points
- Backs libc allocation functions in configurations using this freestanding heap.
- Integrates with `FreeStore`, `FreeList`, and `FreeTrie` for free-block tracking.

## Risks
- No locking appears in this header; concurrent allocation/free would need external synchronization.
- Pointer validation only checks region bounds before converting to `Block`, so corrupted/interior pointers can still assert or corrupt state.
- Alignment and size rules intentionally mirror C allocation contracts and return `nullptr` for invalid requests.

## Test/Build Signals
- Allocator tests should cover zero-size allocation, invalid alignment, split/coalesce, calloc overflow, realloc grow/fail/free semantics, and invalid/double-free assertions.
- Stress tests under ASan/MSan can catch free-store corruption and copy/zero boundary mistakes.
