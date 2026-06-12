# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/is_unsigned.h

## Purpose
Determines whether integral and supported fixed-point types are unsigned.

## Important APIs/Data Structures
Default tests `is_integral_v<T> && T(-1) > T(0)`; fixed-point builds add unsigned fract/accum matches; vector types are forced false when `LIBC_HAS_VECTOR_TYPE` is enabled.

## Control Flow
Compile-time macro branches select fixed-point/vector handling; value is derived through arithmetic comparison plus optional type list matching.

## Dependencies
Depends on libc's local type-trait primitives and macro headers (`config.h`, sometimes `attributes.h`) rather than the C++ standard library. Direct include/build references observed here: #include "include/llvm-libc-macros/stdfix-macros.h", #include "src/__support/CPP/type_traits/bool_constant.h", #include "src/__support/CPP/type_traits/is_integral.h", #include "src/__support/CPP/type_traits/is_same.h", #include "src/__support/CPP/type_traits/remove_cv.h", #include "src/__support/macros/attributes.h", #include "src/__support/macros/config.h", #include <stddef.h>

## Integration Points
Integrated by `src/__support/CPP/type_traits.h` and internal libc templates that need standard-library-free type introspection.

## Risks
Risk is compile-time conformance drift from the standard traits, especially around cv/ref handling, compiler builtin availability, fixed-point/vector extensions, and unsupported primary templates.

## Test/Build Signals
Build signals are compile-only: static assertions in libc type-trait tests and any template code depending on this trait. No runtime test should be necessary beyond consumers compiling. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
