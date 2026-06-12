# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_allocator.h

## Purpose
Declares MemProf allocator types, allocator configuration, per-thread malloc storage, allocation API wrappers, and allocator stats hooks.

## Important APIs/Data Structures
Important declarations include `AllocType`, `InitializeAllocator`, `MemprofMapUnmapCallback`, allocator constants `kAllocatorSpace` and `kAllocatorSize`, `AP64`, `PrimaryAllocator`, `MemprofAllocator`, `AllocatorCache`, `MemprofThreadLocalMallocStorage`, `memprof_memalign`, `memprof_free`, `memprof_delete`, the `memprof_malloc` family, `memprof_malloc_usable_size`, and `PrintInternalAllocatorStats`.

## Control Flow
The header establishes allocator control flow: interceptors pass stack traces and allocation type into these wrappers; implementation uses per-thread caches and callbacks to maintain profile metadata; thread teardown calls `CommitBack` to return cache state.

## Dependencies
Depends on MemProf flags, interceptors, internal declarations, sanitizer allocator templates, and sanitizer lists. It explicitly requires `__x86_64__` and `SANITIZER_CAN_USE_ALLOCATOR64`.

## Integration Points
Integrates with `memprof_allocator.cpp`, malloc and C++ interceptors, thread-local storage in `memprof_thread`, and memory mapping callbacks that update stats and flush shadow memory on unmap.

## Risks
Risks include platform restriction violations, allocator template parameter drift, and mismatch between `AllocType` used by interceptors and deallocator validation or reporting expectations.

## Test/Build Signals
Build signals are compile-time errors on unsupported platforms and allocator64 availability. Tests should include static assertions indirectly through build and runtime allocation/free behavior under threaded workloads.

