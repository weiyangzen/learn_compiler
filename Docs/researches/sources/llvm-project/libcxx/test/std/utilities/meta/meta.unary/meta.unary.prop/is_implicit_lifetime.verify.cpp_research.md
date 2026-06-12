# Research: sources/llvm-project/libcxx/test/std/utilities/meta/meta.unary/meta.unary.prop/is_implicit_lifetime.verify.cpp

## Purpose
This compile-time verification test checks diagnostic or deprecation behavior for std::is_implicit_lifetime. The file is intended to be run by the libc++ verify harness rather than as an ordinary runtime executable.

## Important APIs/Data Structures
- Primary API under test: `std::is_implicit_lifetime`.
- Direct includes: `<type_traits>`.
- Notable local fixtures/helpers: `is_implicit_lifetime`, `IncompleteStruct`, `T`.

## Control Flow
- The verify harness compiles the file expecting annotated diagnostics. The source is not organized around runtime control flow; the important path is compiler semantic analysis of deprecated or constrained `std::is_implicit_lifetime` uses.

## Dependencies
- Lit directives: `UNSUPPORTED: c++03, c++11, c++14, c++17, c++20`; `UNSUPPORTED: apple-clang-17`.
- Header dependencies are limited to `<type_traits>`.
- Depends on libc++ `<type_traits>` and local `test_macros.h` feature macros for standard-version gated assertions.

## Integration Points
- Lives under libc++ `std/utilities/meta/meta.unary`, so it integrates with the type-traits conformance suite rather than production library code. Failures point at libc++ trait implementation, compiler builtins used by those traits, or standard-version gating in `<type_traits>`. The report path mirrors the source path so checklist automation can associate this research item with `sources/llvm-project/libcxx/test/std/utilities/meta/meta.unary/meta.unary.prop/is_implicit_lifetime.verify.cpp`.

## Risks
- False positives are possible if `std::is_implicit_lifetime` is implemented with compiler intrinsics whose behavior differs across Clang, GCC, MSVC, or language modes.
- Incomplete-type probes are sensitive to standard wording and compiler SFINAE behavior.
- Verify/deprecation tests are brittle if diagnostic wording or warning availability changes; the expected-error annotations must track compiler output.

## Test/Build Signals
- Test kind: `verify diagnostic file` in the libc++ lit suite.
- Assertion signals in source: 2 textual `static_assert` entries and 0 textual runtime `assert(` entries.
- Build gating/directives: `UNSUPPORTED: c++03, c++11, c++14, c++17, c++20`; `UNSUPPORTED: apple-clang-17`.
