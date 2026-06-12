# Research: sources/llvm-project/libcxx/include/__cxx03/__atomic/fence.h

## Purpose
`fence.h` implements the standard free functions for atomic thread and signal fences.

## Important APIs/Data Structures
Public APIs are `atomic_thread_fence(memory_order)` and `atomic_signal_fence(memory_order)`.

## Control Flow
Each function forwards its memory order directly to `__cxx_atomic_thread_fence` or `__cxx_atomic_signal_fence` in the low-level atomic backend.

## Dependencies
It depends on `cxx_atomic_impl`, memory-order definitions, and libc++ config.

## Integration Points
The header is included by `<atomic>` to expose standalone fence operations independently of an atomic object.

## Risks
Fence semantics are entirely backend/compiler-defined for the given order; invalid or overly weak orders are a caller correctness issue. Signal fences affect compiler reordering rather than inter-thread hardware synchronization.

## Test/Build Signals
Build signals are successful inclusion and overload resolution. Codegen or runtime tests should verify fences compile for every memory order and produce expected compiler/hardware barriers on supported targets.
