# Research: sources/llvm-project/libcxx/include/__atomic/fence.h

## Purpose
Implements `std::atomic_thread_fence` and `std::atomic_signal_fence` wrappers around compiler/runtime atomic fence builtins.

## Important APIs/Data Structures
Defines the two public fence functions taking `memory_order`. They delegate to `__cxx_atomic_thread_fence` and `__cxx_atomic_signal_fence` or equivalent support functions.

## Control Flow
Each function receives a memory order and immediately forwards it to the corresponding support-layer fence operation. There is no object state or branching beyond any memory-order validation in lower layers.

## Dependencies
Depends on memory_order definitions, atomic support builtins, and libc++ config.

## Integration Points
Included by `<atomic>` to expose process-wide and signal/compiler fence APIs. It shares the same memory_order enum as all atomic operations.

## Risks
Invalid or nonsensical memory orders must be handled consistently with the standard and compiler builtins. Signal fences affect compiler reordering only, so using the wrong backend changes semantics.

## Test/Build Signals
Compile/runtime tests should verify functions are available in all required modes, accept expected memory orders, and lower correctly in codegen-oriented tests where libc++ has them.
