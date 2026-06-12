# Research: sources/llvm-project/libcxx/include/__memory/allocation_guard.h

## Purpose
Implements an exception-safety guard for raw allocator allocations before ownership is transferred to a container or object.

## Important APIs/Data Structures
`__allocation_guard<_Alloc>` stores an allocator, allocation count, and pointer. It exposes `__get()` and `__release_ptr()`.

## Control Flow
The constructor allocates through `allocator_traits`. The destructor deallocates if the pointer has not been released. Move construction and move assignment transfer the pointer and null out the source.

## Dependencies
Uses `allocator_traits`, `addressof`, and move utilities.

## Integration Points
Used in container allocation paths where construction after allocation can throw.

## Risks
Initialization order is important so allocator/count are ready before allocation. Move assignment must deallocate any existing guarded allocation before taking a new one.

## Test/Build Signals
Signals include throwing-constructor container tests, custom allocator deallocation counts, move behavior, release behavior, and constexpr C++26 paths.
