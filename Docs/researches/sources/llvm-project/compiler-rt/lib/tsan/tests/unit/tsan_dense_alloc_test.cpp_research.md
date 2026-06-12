# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/unit/tsan_dense_alloc_test.cpp

## Purpose
This file tests TSan's dense slab allocator used for compact runtime metadata indices.

## Important APIs/data structures
It uses `DenseSlabAlloc`, allocator caches from the TSan processor/runtime, maps allocated indices back to objects, and tracks values with a standard map for validation.

## Control flow
The test allocates many objects, writes identifiable values, validates mapping stability, frees entries, and checks reuse/consistency through allocator cache behavior.

## Dependencies
It depends on `tsan_dense_alloc.h`, `tsan_rtl.h`, `tsan_mman.h`, gtest, and standard library containers/types.

## Integration points
Dense slab allocation backs `MetaMap` heap block and sync object metadata, so this test supports `tsan_sync.cpp` correctness.

## Risks
Allocator index tagging and cache flushing are easy to break if slab parameters change. Tests must account for deterministic but implementation-specific reuse.

## Test/build signals
Passing `DenseSlabAlloc.Basic` indicates allocation, mapping, and free paths are coherent.
