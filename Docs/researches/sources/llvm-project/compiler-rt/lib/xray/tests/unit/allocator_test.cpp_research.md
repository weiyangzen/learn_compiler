# Research: sources/llvm-project/compiler-rt/lib/xray/tests/unit/allocator_test.cpp

## Purpose

`allocator_test.cpp` validates XRay's fixed-size mmap-backed allocator behavior.

## Important APIs and Data Structures

It uses `Allocator<sizeof(T)>`, `Allocator::Allocate()`, a test `TestData` type, and `OddSizedData` to check cache-line boundary sizing.

## Control Flow

Tests construct allocators, allocate blocks, verify null on over-allocation, check boundary behavior for odd sizes, and exercise non-owned backing storage allocation.

## Dependencies

It depends on `xray_allocator.h`, GoogleTest, sanitizer alignment/page behavior, and XRay utility constants such as cache-line sizing.

## Integration Points

The tests cover allocator assumptions used by XRay profiling structures and segmented arrays.

## Risks

Allocator behavior depends on page allocation, cache-line alignment, and fixed maximum memory. Platform mmap/Fuchsia differences are mostly covered through allocator implementation rather than test-specific branches.

## Test and Build Signals

Test signals are `AllocatorTest.Construction`, `Allocate`, `OverAllocate`, `AllocateBoundaries`, and `AllocateFromNonOwned` passing without leaks or alignment failures.
