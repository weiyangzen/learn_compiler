# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_allocator_test.cpp

## Purpose
`sanitizer_allocator_test.cpp` is the main sanitizer allocator unit and stress test suite, covering size-class maps, 32-bit and 64-bit primary allocators, large mmap allocator, combined allocator, local caches, metadata, iteration, page release, and low-level allocator behavior.

## Important APIs/Data Structures
Important test fixtures and helpers include allocator parameter structs `AP64`, `AP64Dyn`, `AP64Compact`, `AP64VeryCompact`, `AP64Dense`, `AP32Compact`, `AP32SeparateBatches`, `TestSizeClassMap()`, `TestSizeClassAllocator()`, `SizeClassAllocatorMetadataStress()`, `SizeClassAllocatorGetBlockBeginStress()`, `TestCombinedAllocator()`, `TestSizeClassAllocatorLocalCache()`, `TestSizeClassAllocatorIteration()`, `TestReleaseFreeMemoryToOS()`, and many `TEST(SanitizerCommon, ...)` cases.

## Control Flow
Tests initialize allocator variants, allocate many chunks across size classes, touch boundary bytes, verify metadata, block begin, pointer ownership, size class, total memory stability, callbacks, iteration, cache draining, overflow/OOM handling, large alignment, packed counters, free-page range tracking, and page release decisions. Platform guards skip variants that are too large, flaky, or unsupported.

## Dependencies
It depends on `sanitizer_allocator.h`, internal allocator utilities, sanitizer common helpers, pthread test wrappers, gtest, random/shuffle/set/vector utilities, and platform feature macros such as `SANITIZER_CAN_USE_ALLOCATOR64`, `SANITIZER_WINDOWS`, and `ALLOCATOR64_SMALL_SIZE`.

## Integration Points
The file validates allocator primitives used by sanitizer runtimes for metadata-heavy allocation, internal allocation, quarantine support, shadow memory helpers, and malloc replacement layers.

## Risks
The suite is disabled for debug builds because it is slow. Some 64-bit tests are skipped on Windows or small-address-space targets due to mapping size and flakiness. Stress loops are large and can cause OOM or long runtimes if guards drift. Test parameter address spaces must stay compatible with platform virtual address limits.

## Test/Build Signals
Build signal is inclusion in `SANITIZER_UNITTESTS`. Runtime signals include passing size-class validation, stable `TotalMemoryUsed()`, correct `GetBlockBegin()` for interior and boundary pointers, callback counts, no cache leaks across threads, and valid free-page release accounting.
