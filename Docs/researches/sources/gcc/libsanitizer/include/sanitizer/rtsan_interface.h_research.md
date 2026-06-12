# Research: sources/gcc/libsanitizer/include/sanitizer/rtsan_interface.h

## Purpose
This header defines the public runtime control API for RealtimeSanitizer. It gives clients a way to suppress and re-enable reporting around code regions that are intentionally incompatible with realtime checks.

## Important APIs/data structures
- `__rtsan_disable()` disables RTSan reporting.
- `__rtsan_enable()` re-enables reporting and is documented as the required pair for `__rtsan_disable()`.
- `__rtsan::ScopedDisabler` is the main C++ convenience wrapper. Under realtime-sanitizer builds it calls the C functions in its constructor/destructor; otherwise it compiles to a no-op RAII object.
- Copy and move operations are deleted to prevent mismatched enable/disable lifetimes.

## Control flow
The header encodes a simple push/pop style flow. C callers must explicitly bracket code with disable/enable. C++ callers can rely on stack unwinding through `ScopedDisabler`, which converts lexical scope exit into a guaranteed re-enable in sanitized builds.

## Dependencies
It depends on `sanitizer/common_interface_defs.h` for calling convention macros and on feature detection via `__has_feature(realtime_sanitizer)`. There is no other local state or data structure dependency in the file.

## Integration points
This file integrates directly with user code that wants scoped suppression. It also integrates with mixed-build environments because the C++ helper degrades to a zero-cost stub when the feature test says realtime sanitizer is absent.

## Risks
The API assumes callers pair disable and enable correctly. A leaked disable in C code would globally suppress future diagnostics. The no-op fallback `ScopedDisabler` also means code can accidentally depend on suppression semantics that do not exist in unsanitized builds.

## Test/build signals
The header is clearly public ABI: C linkage, stable symbol names, and preprocessor branching for feature-gated C++ behavior. There are no explicit tests in the listed subset, so correctness signals come from its simple RAII structure and deleted copy/move operations.
