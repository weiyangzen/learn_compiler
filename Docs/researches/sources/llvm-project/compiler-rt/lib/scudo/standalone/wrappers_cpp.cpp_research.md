# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/wrappers_cpp.cpp

## Purpose
Exports C++ `new` and `delete` operators backed by the same Scudo allocator used for C allocation wrappers.

## Important APIs/Data Structures
Implements scalar/array, nothrow, aligned, sized, and sized-aligned overloads; local hook helpers report allocation and deallocation.

## Control Flow
Each `operator new` calls `Allocator.allocate` with `New` or `NewArray` origin and optional alignment. Each `operator delete` reports deallocation and dispatches to the matching allocator deallocation API.

## Dependencies
Depends on the C wrapper global allocator symbol, Scudo config/interface headers, platform macros, and minimal local definitions of `std::nothrow_t` and `std::align_val_t`.

## Integration Points
This is the C++ ABI boundary for Scudo replacement and intentionally shares the C heap to support cross-allocation patterns.

## Risks
The file defines minimal std types to avoid standard headers; ABI compatibility relies on those definitions matching expected signatures. Allocation hooks mirror C hooks but do not set errno.

## Test/Build Signals
Build signal is weak operator symbol export. Runtime signal is C++ allocation/deallocation tests including aligned and sized delete overloads.
