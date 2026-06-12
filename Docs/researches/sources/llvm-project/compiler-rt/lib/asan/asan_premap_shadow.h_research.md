# Research: sources/llvm-project/compiler-rt/lib/asan/asan_premap_shadow.h

## Purpose
Declares the premap-shadow interface used when ASan reserves shadow memory through an ifunc resolver.

## Important APIs/Data Structures
When `ASAN_PREMAP_SHADOW` is enabled, declares `PremapShadowSize()` and `PremapShadowFailed()`. It always declares the C symbols `__asan_shadow()` and `__asan_premap_shadow()`.

## Control Flow
The header itself has no runtime flow; it exposes the symbols that `asan_premap_shadow.cpp` defines and that shadow setup code or instrumentation can reference.

## Dependencies
Relies on surrounding includes for `uptr` and `INTERFACE_ATTRIBUTE`; the implementation includes ASan mapping details.

## Integration Points
Integrates the ifunc premap mechanism with the rest of ASan's dynamic shadow address logic.

## Risks
The unconditional C declarations mean platform guards must be consistent between users and the implementation. Type changes to `__asan_shadow` affect the resolver signature.

## Test/Build Signals
Header build coverage should include both `ASAN_PREMAP_SHADOW` enabled and disabled configurations and confirm the C symbols remain visible to startup objects.
