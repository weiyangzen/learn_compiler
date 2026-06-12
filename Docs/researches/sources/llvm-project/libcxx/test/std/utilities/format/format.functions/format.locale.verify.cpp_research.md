# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/format.locale.verify.cpp

## Purpose
This negative compile test verifies that invalid compile-time format strings are rejected by the locale overloads of `std::format`. It focuses on the P2216 behavior where many errors that once threw at runtime are now ill-formed during constant evaluation of `basic_format_string`.

## Important APIs and data structures
The file calls `std::format(std::locale(), ...)` with malformed format strings and invalid argument/specifier combinations. It uses `TEST_IGNORE_NODISCARD` to silence nodiscard warnings, and `// expected-error-re` plus `// expected-note` comments for Clang verify-style diagnostics.

## Control flow
All calls live in `void f()`. The narrow section checks lone braces, missing arguments, invalid string options, dynamic width misuse, invalid precision/type combinations, and locale-specific form misuse. The optional wide-character section repeats the same pattern with `L` string literals.

## Dependencies
The file depends only on `<format>`, `<locale>`, and `test_macros.h`. It is unsupported before C++20 and without localization. It also carries an expected-failure marker when floating-point `to_chars` is missing, matching neighboring format tests.

## Integration points
This file pairs with `format.locale.pass.cpp`: the pass test deliberately ignores invalid compile-time cases while this verify test proves they are diagnosed. It integrates with libc++'s Clang verify test runner and the consteval parsing path of `basic_format_string`.

## Risks
The expected diagnostics are regexes around implementation and compiler wording such as consteval failure and `__throw_format_error` notes. Compiler diagnostic changes can require maintenance even when the semantic rejection is still correct. The file does not check runtime `std::format_error` paths; dynamic format tests cover those.

## Test/build signals
Passing means every marked call is rejected during compile-time format-string checking and emits the expected diagnostic pattern. If any call compiles, the verify test fails because the required `expected-error` is missing.
