# Research: sources/gcc/libstdc++-v3/libsupc++/eh_globals.cc

## Purpose
Manages the per-thread `__cxa_eh_globals` state that tracks caught exceptions and uncaught exception counts. It supports both direct TLS storage and gthread-key fallbacks.

## Important APIs/Data Structures
Key exported or locally significant symbols are __cxa_eh_globals, __cxa_get_globals_fast, __cxa_get_globals, __cxa_exception, _Unwind_DeleteException. Visible dependencies include <bits/c++config.h>, <exception>, <cstdlib>, "cxxabi.h", "unwind-cxx.h", "bits/gthr.h", with important configuration macros such as __constinit. The critical data structure is `__cxa_eh_globals`, which holds `caughtExceptions`, `uncaughtExceptions`, and on ARM the propagating-cleanup stack as declared in `unwind-cxx.h`.

## Control Flow
The code selects among native TLS, emulated TLS, or gthread keys. Initialization allocates or returns a thread-local `__cxa_eh_globals`, while cleanup walks any still-caught exceptions and deletes their unwind records before reclaiming the globals object if necessary.

## Dependencies
Direct includes are <bits/c++config.h>, <exception>, <cstdlib>, "cxxabi.h", "unwind-cxx.h", "bits/gthr.h". Most exception-runtime files depend on `unwind-cxx.h` for exception header layouts and on platform unwinder interfaces such as `unwind.h`/`unwind-pe.h` through that shared contract.

## Integration Points
This file integrates into GCC's exception pipeline: compiler-generated landing-pad metadata, unwinder callbacks, the shared layouts in `unwind-cxx.h`, and user-facing `<exception>` or `<typeinfo>` behavior all depend on it.

## Risks
This file participates in exception propagation, so control-flow bugs usually become process termination, leaks, or corrupted unwinder state rather than isolated functional errors.

## Test/Build Signals
Successful `libsupc++` build is only the baseline. Real confidence comes from throw/catch/rethrow stress tests, ABI conformance tests, and target-specific unwinder coverage.
