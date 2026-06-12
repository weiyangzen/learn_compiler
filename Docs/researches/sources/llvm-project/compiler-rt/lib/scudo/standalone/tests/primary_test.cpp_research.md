# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/primary_test.cpp

## Purpose
This file tests Scudo primary size-class allocators directly, across 32-bit and 64-bit primary implementations, different compact pointer modes, memory-tagging capability flags, condition-variable support, random offsets, group sizing, OOM handling, iteration, threading, and release-to-OS behavior.

## Important APIs/Data Structures
Local config templates `TestConfig1` through `TestConfig5` define `Primary` traits such as `SizeClassMap`, `RegionSizeLog`, `GroupSizeLog`, compact pointer type/scale, random offset, map increment, and condition-variable type. `TestAllocator` wraps the selected `SizeClassAllocator32` or `SizeClassAllocator64` and verifies all blocks are released in its destructor. Tests use `SizeClassAllocatorT::allocate`, `deallocate`, `drain`, `destroy`, `releaseToOS`, `iterateOverBlocks`, `disable`, `enable`, stats and fragmentation APIs, and size-class map methods.

## Control Flow
Custom typed-test macros instantiate each test across selected configs. `BasicPrimary` allocates and frees multiple blocks per size class. `Primary64OOM` uses small regions to force failure for the largest class. `PrimaryIterate` records allocations and verifies disabled iteration sees them. `PrimaryThreaded` launches 32 threads with thread-local caches and interleaves allocation, drain, deallocation, and forced release. `ReleaseToOS` checks that a freed two-page allocation can release at least one page. `MemoryGroup` verifies regrouped free blocks are reused from a bounded address span.

## Dependencies
The file includes allocator config wrappers, `condition_variable.h`, `primary32.h`, `primary64.h`, `size_class_map.h`, and the unit test shim. It uses C++ threading, randomization, chrono, containers, and standard allocation helpers.

## Integration Points
The primary allocator is the fast path behind combined allocation for size-class blocks. These tests validate primary behavior independently from chunk headers, quarantine, and secondary allocation, while still exercising the per-thread local cache API used by TSD-backed allocator paths.

## Risks
OOM and memory-group tests depend on region sizes, address-space availability, and randomization. Threaded tests can expose races but do not prove exhaustive interleavings. Fuchsia excludes some configs, so platform-specific coverage differs.

## Test/Build Signals
Passing tests confirm primary configs compile, allocate/deallocate across size classes, release memory, iterate live blocks, and remain stable under multithreaded cache pressure. Failure paths print stats and fragmentation details.
