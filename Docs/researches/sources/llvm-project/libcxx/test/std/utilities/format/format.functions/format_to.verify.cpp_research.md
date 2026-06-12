# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/format_to.verify.cpp

## Purpose
This compile-time negative test verifies invalid non-locale `std::format_to` calls are rejected by `basic_format_string` consteval checking. It is the output-iterator counterpart to `format.verify.cpp`.

## Important APIs and data structures
The file declares external output pointers `char* out` and optionally `wchar_t* wout` as destinations. It then issues malformed `std::format_to` calls annotated with expected Clang verify diagnostics. No runtime assertions are present.

## Control flow
`void f()` lists the invalid narrow format strings and invalid option/type combinations, followed by optional wide equivalents. Cases include unmatched braces, no supplied argument, manual/automatic argument misuse through dynamic width forms, invalid sign/alternate/locale options for strings, invalid precision/type combinations, and type mismatch diagnostics.

## Dependencies
The file includes `<format>` and `test_macros.h`. It is unsupported before C++20 and expected-failing when floating-point `to_chars` is unavailable, consistent with adjacent format tests.

## Integration points
This file complements `format_to.pass.cpp`, which uses an empty exception callback because invalid compile-time strings are supposed to fail compilation. It directly exercises the consteval validation path for `std::format_to` overload resolution with output iterators.

## Risks
The expected diagnostic comments are coupled to compiler/libc++ wording around consteval failures and `__throw_format_error`. The external destination pointers mean the file is only suitable for compile verification, not linking or execution. Runtime invalid format handling for dynamic strings is not covered here.

## Test/build signals
Passing requires all malformed `format_to` calls to produce the annotated diagnostics and no unexpected errors. Missing diagnostics indicate a regression in compile-time format-string validation.
