# Research: sources/llvm-project/libc/src/__support/FPUtil/NearestIntegerOperations.h

## Purpose
Provides constexpr-capable nearest-integer operations for floating-point values.

## Important APIs/Data Structures
Exports `trunc`, `ceil`, `floor`, `round`, `round_using_specific_rounding_mode`, and `round_using_current_rounding_mode` using `FPBits`, rounding macros, and `quick_get_round`.

## Control Flow
Classifies inf/NaN/zero, compares unbiased exponent against fraction width, masks fractional bits for truncation, and adjusts by sign and requested rounding mode for ceiling/floor/nearest cases.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "FEnvImpl.h", #include "FPBits.h", #include "rounding_mode.h", #include "hdr/math_macros.h", #include "src/__support/CPP/type_traits.h", #include "src/__support/common.h", #include "src/__support/macros/config.h"

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
