# Research: sources/llvm-project/libcxx/test/std/experimental/utilities/meta/meta.detect/is_detected_exact.pass.cpp

## Purpose
This libc++ conformance test validates the Library Fundamentals detection idiom trait `std::experimental::is_detected_exact` and its variable template form in `<experimental/type_traits>`. It is scoped to the experimental meta-detection utilities and intentionally excludes C++03/C++11 through lit directives.

## Important APIs/data structures
The test operation alias and fixture structs distinguish an exact detected type from missing or merely convertible expressions. The file uses `namespace ex = std::experimental`, trait aliases, fixture structs, and `static_assert` as the test harness.

## Control flow
Template instantiations drive SFINAE: each `test<T, bool>()` case forces the trait to evaluate the detected `Foo()` expression and compare the exact resulting type with the expected type.

## Dependencies
The direct dependency surface is `<experimental/type_traits>`, `<string>`, `<utility>`, `"test_macros.h"`. Lit/build annotations are `UNSUPPORTED: c++03, c++11`.

## Integration points
The test integrates with libc++ experimental type-traits coverage and exercises the public detection-idiom names that downstream code uses for SFINAE-friendly expression probing.

## Risks
The main risk is accidentally accepting expressions that are only convertible when an exact type is required, rejecting valid conversions for the convertible trait, or making `nonesuch` accidentally usable and breaking detection fallback semantics.

## Test/build signals
Expected signals are clean compilation for `.pass.cpp` files, expected diagnostics for `.verify.cpp`, and successful compile-time assertions such as `b == ex::is_detected_exact <int`; `b == ex::is_detected_exact_v<int`; `b == ex::is_detected_exact <int, callFoo, T>::value, ""`; `b == ex::is_detected_exact_v<int, callFoo, T>, ""`.
