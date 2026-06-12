# Research: sources/gcc/libstdc++-v3/libsupc++/eh_call.cc

## Purpose
Implements compiler-facing helpers such as `__cxa_call_terminate` and `__cxa_call_unexpected`, handling the delicate control flow that occurs when exception propagation itself fails.

## Important APIs/Data Structures
Key exported or locally significant symbols are __cxa_call_terminate, _Unwind_Exception, __cxa_begin_catch, __cxa_exception, __cxa_call_unexpected, _Unwind_Word, _Unwind_Ptr, __cxa_end_catch, and 4 more. Visible dependencies include <bits/c++config.h>, <cstdlib>, <bits/exception_defines.h>, "unwind-cxx.h", "unwind-pe.h".

## Control Flow
Termination flow enters the current catch context with `__cxa_begin_catch`, consults the exception header for saved handlers, and then dispatches to `__terminate` or `__unexpected`. The unexpected path may inspect cached LSDA data and uses RAII to guarantee `__cxa_end_catch` if control leaves via a nested throw.

## Dependencies
Direct includes are <bits/c++config.h>, <cstdlib>, <bits/exception_defines.h>, "unwind-cxx.h", "unwind-pe.h". Most exception-runtime files depend on `unwind-cxx.h` for exception header layouts and on platform unwinder interfaces such as `unwind.h`/`unwind-pe.h` through that shared contract.

## Integration Points
This file integrates into GCC's exception pipeline: compiler-generated landing-pad metadata, unwinder callbacks, the shared layouts in `unwind-cxx.h`, and user-facing `<exception>` or `<typeinfo>` behavior all depend on it.

## Risks
This file participates in exception propagation, so control-flow bugs usually become process termination, leaks, or corrupted unwinder state rather than isolated functional errors.

## Test/Build Signals
Successful `libsupc++` build is only the baseline. Real confidence comes from throw/catch/rethrow stress tests, ABI conformance tests, and target-specific unwinder coverage.
