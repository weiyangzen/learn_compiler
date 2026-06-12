# Research: sources/gcc/libstdc++-v3/libsupc++/eh_term_handler.h

## Purpose
Chooses the default terminate handler at compile time, preferring the verbose handler for hosted verbose builds and `std::abort` for smaller or freestanding configurations.

## Important APIs/Data Structures
Key exported or locally significant symbols are none. Visible dependencies include <bits/c++config.h>, <cstdlib>, with important configuration macros such as _GLIBCXX_DEFAULT_TERM_HANDLER.

## Control Flow
Preprocessor branches choose the default terminate hook based on hosted/freestanding mode, verbose diagnostics support, and whether language exceptions are enabled.

## Dependencies
Direct includes are <bits/c++config.h>, <cstdlib>. Most exception-runtime files depend on `unwind-cxx.h` for exception header layouts and on platform unwinder interfaces such as `unwind.h`/`unwind-pe.h` through that shared contract.

## Integration Points
This file integrates into GCC's exception pipeline: compiler-generated landing-pad metadata, unwinder callbacks, the shared layouts in `unwind-cxx.h`, and user-facing `<exception>` or `<typeinfo>` behavior all depend on it.

## Risks
This file participates in exception propagation, so control-flow bugs usually become process termination, leaks, or corrupted unwinder state rather than isolated functional errors.

## Test/Build Signals
Successful `libsupc++` build is only the baseline. Real confidence comes from throw/catch/rethrow stress tests, ABI conformance tests, and target-specific unwinder coverage.
