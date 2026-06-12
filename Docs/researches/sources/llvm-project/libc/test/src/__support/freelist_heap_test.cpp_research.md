# Research: sources/llvm-project/libc/test/src/__support/freelist_heap_test.cpp

## Purpose
This file tests `FreeListHeap`, libc's allocator built on `Block` and free-list storage. It validates allocation, free, realloc, calloc, aligned allocation, and global allocator initialization behavior.

## Important APIs/Data Structures
Important types are `FreeListHeap`, `FreeListHeapBuffer<N>`, global `freelist_heap`, `Block`, `span<byte>`, and `byte`. Tested methods include `allocate`, `free`, `realloc`, `calloc`, `aligned_allocate`, and `region`. The file also defines assembly symbols `_end` and `__llvm_libc_heap_limit` to model global heap bounds.

## Control Flow
A macro `TEST_FOR_EACH_ALLOCATOR` runs many tests against both a local heap over a stack buffer and the global `freelist_heap` placement-new initialized in `SetUp`. Tests check non-null allocations, non-overlap, reuse after free, failure when too large or full, pointer alignment, realloc success/content preservation/failure semantics, calloc zeroing, zero-size allocation rejection, valid aligned allocations, unaligned underlying buffer handling, and invalid alignment/size rejection.

## Dependencies
It depends on `CPP/span.h`, `freelist_heap.h`, libc config macros, `memcmp`, `memcpy`, and the unit test framework. The inline assembly assumes a target/toolchain that accepts the symbol definitions.

## Integration Points
This test exercises the allocator API that backs libc dynamic allocation support. It ties together `Block`, free store structures, and global heap initialization.

## Risks
The global allocator path intentionally leaks allocations across tests, as noted in the source comments, so tests must tolerate reduced global heap capacity. The test is single-threaded and uses small fixed buffers. Assembly-defined heap symbols can be toolchain/target sensitive.

## Test/Build Signals
Passing indicates local and global free-list heaps can allocate, free, realloc, zero-fill, align, reject invalid requests, and preserve contents through representative allocator operations.
