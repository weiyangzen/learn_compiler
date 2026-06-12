# Research: sources/llvm-project/libcxx/test/std/experimental/utilities/meta/meta.detect/nonesuch.verify.cpp

## Purpose
This libc++ conformance test validates negative compile-time guarantees for `std::experimental::nonesuch` in `<experimental/type_traits>`. It is scoped to the experimental meta-detection utilities and intentionally excludes C++03/C++11 through lit directives.

## Important APIs/data structures
`nonesuch` is treated as a poison-pill type: construction, copying, destruction, and assignment are intentionally unavailable. The file uses `namespace ex = std::experimental`, trait aliases, fixture structs, and `static_assert` as the test harness.

## Control flow
The verify test uses marked ill-formed expressions to ensure the compiler produces expected diagnostics when code tries to create, copy, destroy, or assign `nonesuch`.

## Dependencies
The direct dependency surface is `<experimental/type_traits>`, `<string>`, `"test_macros.h"`. Lit/build annotations are `UNSUPPORTED: c++03, c++11`.

## Integration points
The test integrates with libc++ experimental type-traits coverage and exercises the public detection-idiom names that downstream code uses for SFINAE-friendly expression probing.

## Risks
The main risk is accidentally accepting expressions that are only convertible when an exact type is required, rejecting valid conversions for the convertible trait, or making `nonesuch` accidentally usable and breaking detection fallback semantics.

## Test/build signals
Expected signals are clean compilation for `.pass.cpp` files, expected diagnostics for `.verify.cpp`, and successful compile-time assertions such as The file relies on successful compilation or lit diagnostics rather than many runtime assertions..
