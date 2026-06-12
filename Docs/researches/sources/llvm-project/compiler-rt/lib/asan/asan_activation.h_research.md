# Research: sources/llvm-project/compiler-rt/lib/asan/asan_activation.h

## Purpose

`asan_activation.h` declares the ASan-private activation and deactivation entry points implemented in `asan_activation.cpp`.

## Important APIs/Data Structures

The header declares `__asan::AsanDeactivate()` and `__asan::AsanActivate()`. It defines no data structures.

## Control Flow

Callers include this header and invoke deactivation to put ASan into a low-overhead disabled state, then activation to restore selected runtime behavior.

## Dependencies

The header has only include guards and the `__asan` namespace; implementation dependencies are isolated in the `.cpp` file.

## Integration Points

ASan runtime initialization and control paths use this header to access activation behavior without depending on the internal snapshot structure.

## Risks

The header exposes only raw functions, so correct pairing and state sequencing are enforced in implementation rather than by type system.

## Test/Build Signals

Build signals are successful inclusion by ASan runtime files. Runtime signals come from activation/deactivation tests through the implementation.
