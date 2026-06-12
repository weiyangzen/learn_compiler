# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/is_signed.h

## Purpose
Determines whether arithmetic and supported fixed-point types are signed.

## Important APIs/Data Structures
Default `is_signed<T>` tests `is_arithmetic_v<T> && T(-1) < T(0)` and provides conversion/call operators; fixed-point builds add a cv-stripping match list for signed fract/accum types.

## Control Flow
Compile-time branch on `LIBC_COMPILER_HAS_FIXED_POINT`; value expression combines arithmetic comparison with optional fixed-point type membership.

## Dependencies
Depends on libc's local type-trait primitives and macro headers (`config.h`, sometimes `attributes.h`) rather than the C++ standard library. Direct include/build references observed here: #include "include/llvm-libc-macros/stdfix-macros.h", #include "src/__support/CPP/type_traits/bool_constant.h", #include "src/__support/CPP/type_traits/is_arithmetic.h", #include "src/__support/CPP/type_traits/is_same.h", #include "src/__support/CPP/type_traits/remove_cv.h", #include "src/__support/macros/attributes.h", #include "src/__support/macros/config.h"

## Integration Points
Integrated by `src/__support/CPP/type_traits.h` and internal libc templates that need standard-library-free type introspection.

## Risks
Risk is compile-time conformance drift from the standard traits, especially around cv/ref handling, compiler builtin availability, fixed-point/vector extensions, and unsupported primary templates.

## Test/Build Signals
Build signals are compile-only: static assertions in libc type-trait tests and any template code depending on this trait. No runtime test should be necessary beyond consumers compiling. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
