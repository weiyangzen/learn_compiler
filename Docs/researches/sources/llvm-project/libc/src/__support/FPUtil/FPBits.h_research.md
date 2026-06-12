# Research: sources/llvm-project/libc/src/__support/FPUtil/FPBits.h

## Purpose
Core floating-point bit representation layer shared with libc++ constraints in mind.

## Important APIs/Data Structures
Defines `FPType`, `FPLayout`, `FPStorage`, semantic representation classes, `FPRep`, and `FPBits<T>`, with storage constants, masks, sign/exponent/mantissa accessors, classifiers, and value builders for zeros, infinities, NaNs, normals, and subnormals.

## Control Flow
Type-specific layout selection maps native FP types to unsigned storage. Operations bit-cast values, mask or merge sign/exponent/significand fields, classify encodings, and reconstruct native values with `get_val()`.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "hdr/stdint_proxy.h", #include "src/__support/CPP/bit.h", #include "src/__support/CPP/type_traits.h", #include "src/__support/common.h", #include "src/__support/libc_assert.h"       // LIBC_ASSERT, #include "src/__support/macros/attributes.h" // LIBC_INLINE, LIBC_INLINE_VAR, #include "src/__support/macros/config.h", #include "src/__support/macros/properties/types.h" // LIBC_TYPES_HAS_FLOAT128, plus 3 more.

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
