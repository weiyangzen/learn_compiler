# Research: sources/gcc/libstdc++-v3/libsupc++/eh_unex_handler.cc

## Purpose
Defines the process-wide `__unexpected_handler` variable used by legacy unexpected-specification flows.

## Important APIs/Data Structures
Key exported or locally significant symbols are none. Visible dependencies include "unwind-cxx.h".

## Control Flow
Control flow is limited to static initialization of the exported unexpected-handler variable to `std::terminate`.

## Dependencies
Direct includes are "unwind-cxx.h". Most exception-runtime files depend on `unwind-cxx.h` for exception header layouts and on platform unwinder interfaces such as `unwind.h`/`unwind-pe.h` through that shared contract.

## Integration Points
This file integrates into GCC's exception pipeline: compiler-generated landing-pad metadata, unwinder callbacks, the shared layouts in `unwind-cxx.h`, and user-facing `<exception>` or `<typeinfo>` behavior all depend on it.

## Risks
This file participates in exception propagation, so control-flow bugs usually become process termination, leaks, or corrupted unwinder state rather than isolated functional errors.

## Test/Build Signals
Successful `libsupc++` build is only the baseline. Real confidence comes from throw/catch/rethrow stress tests, ABI conformance tests, and target-specific unwinder coverage.
