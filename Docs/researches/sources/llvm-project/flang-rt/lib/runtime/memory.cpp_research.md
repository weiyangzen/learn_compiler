# Research: sources/llvm-project/flang-rt/lib/runtime/memory.cpp

## Purpose
`memory.cpp` provides small runtime allocation wrappers that either return usable memory or terminate with a runtime diagnostic. It centralizes basic allocation, reallocation, and free behavior for runtime internals.

## Important APIs/Data Structures
The public functions are `AllocateMemoryOrCrash(const Terminator &, std::size_t)`, `ReallocateMemoryOrCrash(const Terminator &, void *, std::size_t)`, and `FreeMemory(void *)`. They use `Terminator` for fatal diagnostics.

## Control Flow
Allocation calls `std::malloc`; reallocation calls `Fortran::runtime::realloc`; both crash only when a nonzero requested size cannot be satisfied. Zero-byte requests may return `nullptr` without error. `FreeMemory` directly calls `std::free`.

## Dependencies
The file includes runtime memory declarations, terminator support, runtime tools, freestanding tools, and `<cstdlib>`.

## Integration Points
Many runtime subsystems use these wrappers for statement objects, saved strings, descriptors, ragged arrays, and other internal allocations where failure is unrecoverable.

## Risks
The wrappers are intentionally fatal for nonzero allocation failures, so callers needing recoverable allocation status must use other APIs. Reallocation behavior depends on the runtime `realloc` wrapper rather than directly on the C library.

## Test/Build Signals
Tests can check zero-size behavior, successful allocation/free, and fault-injected allocation failure diagnostics. Build signals include compatibility with offload API grouping.
