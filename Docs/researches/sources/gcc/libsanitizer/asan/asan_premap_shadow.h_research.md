# Research: sources/gcc/libsanitizer/asan/asan_premap_shadow.h

## Purpose
Declares the small interface for ASan’s shadow pre-mapping support. It exposes the helpers and special symbols needed by platform code to cooperate with the ifunc-based premap mechanism.

## Important APIs/data structures
- `uptr PremapShadowSize();`
- `bool PremapShadowFailed();`
- `extern "C" INTERFACE_ATTRIBUTE void __asan_shadow();`
- `extern "C" decltype(__asan_shadow)* __asan_premap_shadow();`

## Control flow
This header is declarative. On builds with `ASAN_PREMAP_SHADOW`, platform code can query shadow size and failure state; regardless of that macro, the special `__asan_shadow` and resolver declarations define the symbol-level integration used by the premap machinery.

## Dependencies
- Assumes surrounding inclusion context provides `ASAN_PREMAP_SHADOW`, `uptr`, and `INTERFACE_ATTRIBUTE`.
- Implemented by `asan_premap_shadow.cpp`.

## Integration points
- Included by `asan_linux.cpp` and any code that needs to reason about pre-mapped shadow state.
- Forms the interface boundary between early symbol-resolution logic and later runtime shadow setup.

## Risks
- The declarations are tightly coupled to the special ifunc/export semantics in the implementation; careless edits could break loader behavior even if C++ compilation still succeeds.

## Test/build signals
- Build validation is mostly binary: premap-enabled targets either compile and link this support correctly or fail at load/startup time.
