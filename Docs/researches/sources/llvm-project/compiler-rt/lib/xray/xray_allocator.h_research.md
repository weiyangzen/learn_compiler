# Research: sources/llvm-project/compiler-rt/lib/xray/xray_allocator.h

## Purpose

`xray_allocator.h` defines mmap/VMO-backed allocation helpers and a bounded cache-line-aligned allocator used by XRay profiling structures.

## Important APIs and Data Structures

Important APIs are `allocate<T>()`, `deallocate<T>()`, `allocateBuffer<T>()`, `deallocateBuffer<T>()`, `initArray<T>()`, and template `Allocator<N>` with `Allocate()` and move support. `Allocator<N>::Block::Size` rounds allocations to cache-line boundaries.

## Control Flow

Low-level helpers map page-rounded memory through Fuchsia VMOs or POSIX `mmap`. `Allocator<N>` lazily obtains a backing store, aligns the first block to a cache line, hands out fixed-size blocks under a spin mutex, and releases owned memory in the destructor.

## Dependencies

It depends on sanitizer common memory/page/mutex APIs, Fuchsia or POSIX mapping APIs, XRay definitions/utilities, and C++ placement-new/forwarding support.

## Integration Points

The allocator backs XRay profiling containers such as segmented arrays and function-call tries where sanitizer runtime allocation must be controlled and non-instrumented.

## Risks

Alignment and maximum-memory accounting must remain correct or profiling data structures can overlap or waste memory. Non-owned backing stores must not be unmapped. Allocation functions are marked never-instrumented to avoid recursion.

## Test and Build Signals

Test signals include `allocator_test.cpp` construction, allocation, over-allocation, boundary, and non-owned storage cases. Runtime signals are profiling mode allocations succeeding without sanitizer allocator recursion.
