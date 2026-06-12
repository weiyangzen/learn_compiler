# Research: sources/llvm-project/libc/fuzzing/__support/freelist_heap_fuzz.cpp

## Purpose
Fuzzes LLVM libc's `FreeListHeap` allocation, aligned allocation, reallocation, calloc, and free behavior.

## Important APIs/data structures
Defines an assembly `_end` and `__llvm_libc_heap_limit`, an `Alloc` record with pointer/size/alignment/canary, `AllocVec` backed by the fuzzed heap, `choose<T>` byte readers, `AllocType`, and a `FreeListHeapBuffer<heap_size>`.

## Control flow
`LLVMFuzzerTestOneInput` consumes bytes in a loop. It either allocates using a selected allocation operation or frees a selected outstanding allocation. It checks alignment, calloc zeroing, canary preservation, and updates allocation tracking.

## Dependencies
Depends on `freelist_heap.h`, `Block::MIN_ALIGN`, LLVM libc inline memory helpers, `cpp::optional`, and `cpp::bit_ceil`.

## Integration points
Registered by `fuzzing/__support/CMakeLists.txt` only for non-GPU full builds.

## Risks
The tracking vector uses the same heap under test, so allocator corruption can affect the harness itself. The fuzzer returns early for insufficient data, zero-size realloc input, or allocation tracking failure.

## Test/build signals
Building `freelist_heap_fuzz` and running it under libFuzzer should trap on allocator invariant violations such as misalignment, canary corruption, or nonzero calloc memory.
