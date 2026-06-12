# Research: sources/gcc/libstdc++-v3/libsupc++/eh_throw.cc

## Purpose
Implements the core throwing path: initialize the primary exception header, record handlers, raise through the unwinder, and support `__cxa_rethrow` semantics.

## Important APIs/Data Structures
Key exported or locally significant symbols are _Unwind_Reason_Code, _Unwind_Exception, __cxa_refcounted_exception, _Unwind_DeleteException, __cxa_free_exception, __cxa_init_primary_exception, __cxa_throw, __cxa_eh_globals, and 9 more. Visible dependencies include <bits/c++config.h>, "unwind-cxx.h", "eh_atomics.h".

## Control Flow
Throwing allocates or receives an exception object, initializes the header with destructor and handler snapshots, increments uncaught count, and calls the platform unwinder. If unwinding fails, it enters the catch machinery and terminates. Rethrow reuses the currently caught header, marks it as rethrown, adjusts counts, and raises it again.

## Dependencies
Direct includes are <bits/c++config.h>, "unwind-cxx.h", "eh_atomics.h". Most exception-runtime files depend on `unwind-cxx.h` for exception header layouts and on platform unwinder interfaces such as `unwind.h`/`unwind-pe.h` through that shared contract.

## Integration Points
This file integrates into GCC's exception pipeline: compiler-generated landing-pad metadata, unwinder callbacks, the shared layouts in `unwind-cxx.h`, and user-facing `<exception>` or `<typeinfo>` behavior all depend on it.

## Risks
This file participates in exception propagation, so control-flow bugs usually become process termination, leaks, or corrupted unwinder state rather than isolated functional errors.

## Test/Build Signals
Successful `libsupc++` build is only the baseline. Real confidence comes from throw/catch/rethrow stress tests, ABI conformance tests, and target-specific unwinder coverage.
