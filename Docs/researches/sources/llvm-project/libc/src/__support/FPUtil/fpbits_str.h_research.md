# Research: sources/llvm-project/libc/src/__support/FPUtil/fpbits_str.h

## Purpose
Formats `FPBits` values for diagnostics.

## Important APIs/Data Structures
Defines `details::ZeroPaddedHexFmt<T>` and `str(fputil::FPBits<T>)`, returning a `cpp::string` with raw bits, sign, biased exponent, mantissa, and x86-80 implicit bit when applicable.

## Control Flow
Special-cases NaN and infinities, then appends zero-padded hexadecimal fields using `IntegerToString` helpers.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "src/__support/CPP/string.h", #include "src/__support/CPP/type_traits.h", #include "src/__support/FPUtil/FPBits.h", #include "src/__support/integer_to_string.h", #include "src/__support/macros/attributes.h", #include "src/__support/macros/config.h"

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
