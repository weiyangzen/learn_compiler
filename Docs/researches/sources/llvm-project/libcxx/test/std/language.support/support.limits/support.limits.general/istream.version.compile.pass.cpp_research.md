# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/istream.version.compile.pass.cpp

## Purpose
This generated compile-pass test checks the `<istream>` contribution to feature-test macro availability. Its focus is the `char8_t` library macro in stream extraction contexts.

## Important APIs and data structures
The only feature-test macro under test is `__cpp_lib_char8_t`. The expected value is `201907L` for C++20 and later. It must not be defined in C++17 or earlier branches.

## Control flow
The file includes `<istream>` and `test_macros.h`. It then selects a dialect branch through `TEST_STD_VER`: pre-C++14, C++14, and C++17 reject `__cpp_lib_char8_t`; C++20, C++23, and C++26-or-later require it and check the value `201907L`.

## Dependencies
The test depends on the `<istream>` header and `test_macros.h`. It is marked `// UNSUPPORTED: no-localization`, so the lit suite omits it when localization and iostream support are disabled.

## Integration points
This source is part of libc++'s generated support-limits tests. It should stay aligned with the `char8_t` macro definitions in `<istream>`, other character-oriented headers, and `<version>`.

## Risks
The main risk is cross-header inconsistency: `__cpp_lib_char8_t` is tested in several headers, so a header-local omission can make feature detection depend on include order. Incorrectly exposing the macro before C++20 would be a dialect conformance bug.

## Test/build signals
A clean compile confirms that `<istream>` provides the expected macro state for the active standard mode. Failures surface as direct preprocessor `#error` diagnostics.
