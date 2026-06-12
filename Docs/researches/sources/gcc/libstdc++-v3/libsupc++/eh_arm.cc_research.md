# Research: sources/gcc/libstdc++-v3/libsupc++/eh_arm.cc

## Purpose
Provides ARM EABI-specific exception matching and cleanup helpers, including `__cxa_type_match` and cleanup stack handling that differ from the generic unwinder contract.

## Important APIs/Data Structures
Key exported or locally significant symbols are __cxa_type_match_result, __cxa_type_match, _Unwind_Exception, __cxa_exception, __cxa_dependent_exception, __cxa_begin_catch, __cxa_begin_cleanup, __cxa_eh_globals, and 3 more. Visible dependencies include <cxxabi.h>, "unwind-cxx.h".

## Control Flow
The ARM matcher loads the thrown exception header, extracts the primary or dependent exception state, applies `__cxa_type_match`, and adjusts the catch pointer. Cleanup helpers update per-thread propagation state when cleanup landing pads begin or end.

## Dependencies
Direct includes are <cxxabi.h>, "unwind-cxx.h". Most exception-runtime files depend on `unwind-cxx.h` for exception header layouts and on platform unwinder interfaces such as `unwind.h`/`unwind-pe.h` through that shared contract.

## Integration Points
This file integrates into GCC's exception pipeline: compiler-generated landing-pad metadata, unwinder callbacks, the shared layouts in `unwind-cxx.h`, and user-facing `<exception>` or `<typeinfo>` behavior all depend on it.

## Risks
This file participates in exception propagation, so control-flow bugs usually become process termination, leaks, or corrupted unwinder state rather than isolated functional errors.

## Test/Build Signals
Successful `libsupc++` build is only the baseline. Real confidence comes from throw/catch/rethrow stress tests, ABI conformance tests, and target-specific unwinder coverage.
