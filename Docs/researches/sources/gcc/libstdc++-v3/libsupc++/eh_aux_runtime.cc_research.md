# Research: sources/gcc/libstdc++-v3/libsupc++/eh_aux_runtime.cc

## Purpose
Implements small ABI helper entry points that translate runtime-detected EH failures into throws of `std::bad_cast`, `std::bad_typeid`, or `std::bad_array_new_length`.

## Important APIs/Data Structures
Key exported or locally significant symbols are __cxa_bad_cast, __cxa_bad_typeid, __cxa_throw_bad_array_new_length. Visible dependencies include "typeinfo", "exception", "new", <cstdlib>, "unwind-cxx.h", <bits/exception_defines.h>.

## Control Flow
Each helper is a tiny bridge that immediately throws the corresponding standard exception object, centralizing those ABI entry points in one place.

## Dependencies
Direct includes are "typeinfo", "exception", "new", <cstdlib>, "unwind-cxx.h", <bits/exception_defines.h>. Most exception-runtime files depend on `unwind-cxx.h` for exception header layouts and on platform unwinder interfaces such as `unwind.h`/`unwind-pe.h` through that shared contract.

## Integration Points
This file integrates into GCC's exception pipeline: compiler-generated landing-pad metadata, unwinder callbacks, the shared layouts in `unwind-cxx.h`, and user-facing `<exception>` or `<typeinfo>` behavior all depend on it.

## Risks
This file participates in exception propagation, so control-flow bugs usually become process termination, leaks, or corrupted unwinder state rather than isolated functional errors.

## Test/Build Signals
Successful `libsupc++` build is only the baseline. Real confidence comes from throw/catch/rethrow stress tests, ABI conformance tests, and target-specific unwinder coverage.
