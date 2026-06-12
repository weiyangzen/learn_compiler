# Research: sources/llvm-project/libcxx/test/std/experimental/utilities/meta/meta.detect/is_detected_convertible.pass.cpp

## Purpose
This libc++ conformance test validates the Library Fundamentals detection idiom trait `std::experimental::is_detected_convertible` and its variable template form in `<experimental/type_traits>`. It is scoped to the experimental meta-detection utilities and intentionally excludes C++03/C++11 through lit directives.

## Important APIs/data structures
`callFoo`, `yesFoo`, `noFoo`, `wrongFoo`, and `convertibleFoo` model success, missing member, wrong result type, and convertible result cases. The file uses `namespace ex = std::experimental`, trait aliases, fixture structs, and `static_assert` as the test harness.

## Control flow
The test instantiates `test<T, bool>()` for each fixture type and compares both `is_detected_convertible<Expected, Op, T>::value` and `is_detected_convertible_v` against the expected boolean at compile time.

## Dependencies
The direct dependency surface is `<experimental/type_traits>`, `<string>`, `<utility>`, `"test_macros.h"`. Lit/build annotations are `UNSUPPORTED: c++03, c++11`.

## Integration points
The test integrates with libc++ experimental type-traits coverage and exercises the public detection-idiom names that downstream code uses for SFINAE-friendly expression probing.

## Risks
The main risk is accidentally accepting expressions that are only convertible when an exact type is required, rejecting valid conversions for the convertible trait, or making `nonesuch` accidentally usable and breaking detection fallback semantics.

## Test/build signals
Expected signals are clean compilation for `.pass.cpp` files, expected diagnostics for `.verify.cpp`, and successful compile-time assertions such as `b == ex::is_detected_convertible <int`; `b == ex::is_detected_convertible_v<int`; `b == ex::is_detected_convertible <int, callFoo, T>::value, ""`; `b == ex::is_detected_convertible_v<int, callFoo, T>, ""`.
