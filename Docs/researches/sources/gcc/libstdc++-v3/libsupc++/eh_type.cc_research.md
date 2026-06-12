# Research: sources/gcc/libstdc++-v3/libsupc++/eh_type.cc

## Purpose
Implements `__cxa_current_exception_type`, allowing library code to query the active exception's RTTI from the current catch context.

## Important APIs/Data Structures
Key exported or locally significant symbols are __cxa_current_exception_type, __cxa_eh_globals, __cxa_get_globals, __cxa_exception, __cxa_dependent_exception. Visible dependencies include <typeinfo>, <cxxabi.h>, "unwind-cxx.h".

## Control Flow
The function inspects the thread-local caught-exception stack, normalizes dependent exceptions back to the primary header when needed, and returns the active `exceptionType` pointer or null if no C++ exception is currently caught.

## Dependencies
Direct includes are <typeinfo>, <cxxabi.h>, "unwind-cxx.h". Most exception-runtime files depend on `unwind-cxx.h` for exception header layouts and on platform unwinder interfaces such as `unwind.h`/`unwind-pe.h` through that shared contract.

## Integration Points
This file integrates into GCC's exception pipeline: compiler-generated landing-pad metadata, unwinder callbacks, the shared layouts in `unwind-cxx.h`, and user-facing `<exception>` or `<typeinfo>` behavior all depend on it.

## Risks
This file participates in exception propagation, so control-flow bugs usually become process termination, leaks, or corrupted unwinder state rather than isolated functional errors.

## Test/Build Signals
Successful `libsupc++` build is only the baseline. Real confidence comes from throw/catch/rethrow stress tests, ABI conformance tests, and target-specific unwinder coverage.
