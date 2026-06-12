# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.fmt.string/ctor.verify.cpp

## Purpose
This verify test checks the consteval `basic_format_string` constructor's compile-time validation. It ensures invalid or argument-mismatched format strings are diagnosed during constant evaluation.

## Important APIs/Data Structures
The central type is `std::basic_format_string<charT, Args...>`. Test cases include no-argument strings, replacement fields, nested replacement fields, invalid presentation types, and invalid precision syntax.

## Control Flow
`run()` constructs several `basic_format_string` objects. Valid strings are unannotated, while invalid strings have `expected-error-re` comments requiring diagnostics that the consteval call is not a constant expression.

## Dependencies
The file includes `<format>`, `<string_view>`, and `test_macros.h`. libc++ supports this in C++20 as an extension; the file skips non-libc++ C++20 modes.

## Integration Points
`basic_format_string` is the type behind `std::format_string` and compile-time checked format function overloads. This test protects format parser integration with argument type checking.

## Risks
Diagnostic wording can change, and invalid-format detection must stay synchronized between narrow and wide parsers. Runtime dynamic-format paths must not be conflated with this consteval path.

## Test/Build Signals
Success means valid cases compile and annotated invalid cases produce expected compile-time errors. Extra or missing diagnostics fail the verify run.
