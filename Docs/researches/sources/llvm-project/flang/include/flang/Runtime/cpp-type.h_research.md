# Research: sources/llvm-project/flang/include/flang/Runtime/cpp-type.h

## Purpose
Maps Fortran intrinsic type categories and kind values to the concrete C++ types used by the runtime.

## Important APIs/Data Structures
- `CppTypeForHelper<CAT, KIND>` and alias `CppTypeFor<CAT, KIND>`.
- `HasCppTypeFor<CAT, KIND>` compile-time availability predicate.
- Integer and unsigned kinds map through host signed/unsigned integer helpers.
- Real kinds map to `std::float16_t`, `std::bfloat16_t`, `float`, `double`, `CppFloat80Type`, or `CppFloat128Type` depending on feature macros.
- Complex kinds map to `rtcmplx::complex<real-kind>`.
- Character kinds map to `char`, `char16_t`, and `char32_t`; logical kind 1 maps to `bool`, other logical kinds to signed integer storage.

## Control Flow
There is no runtime control flow. Template specialization and preprocessor feature tests select types at compile time.

## Dependencies
Includes Fortran constants, float80/float128 support, uint128 support, runtime complex abstraction, `<cstdint>`, optional `<stdfloat>`, and `<type_traits>`.

## Integration Points
This is a foundational header for typed runtime entry declarations in numeric, reduction, reduce, MATMUL, and transformational APIs. It keeps compiler lowering and runtime implementation aligned on C++ type choices for Fortran kinds.

## Risks
Feature macro mismatches can make declarations disappear or map to unexpected host types. The `__STDCPP_FLOAT128_t` conditional appears case-sensitive and should be watched because the standard macro spelling elsewhere is uppercase `_T`. Logical kind mapping differs for kind 1 versus larger kinds.

## Test/Build Signals
Compile-time tests should instantiate expected `CppTypeFor` mappings under different target feature sets. Runtime/link tests should cover real10/real16 and 128-bit integer availability gates where supported.
