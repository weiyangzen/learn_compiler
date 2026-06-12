# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/string-literal-with-embedded-nul.cpp

## Purpose
This fixture validates `bugprone-string-literal-with-embedded-nul`, detecting suspicious embedded NUL sequences in narrow and wide string literals and in comparisons involving `std::string`.

## Important APIs/Data Structures
Minimal `std::allocator`, `std::char_traits`, `std::basic_string`, `std::string`, and `std::wstring` declarations support string construction and comparison tests. Global arrays define valid escapes, suspicious `\0x..` sequences, pure NUL strings, concatenated literals, and wide variants.

## Control Flow
The file is mostly declaration based, followed by `TestA` and `TestW` expression tests. It checks array initialization, `std::string`/`std::wstring` construction, equality comparisons, and cases that should not warn.

## Dependencies
The RUN line invokes `%check_clang_tidy %s bugprone-string-literal-with-embedded-nul %t`. All needed string declarations are local.

## Integration Points
It connects the checker to literal token spelling, escape-sequence interpretation, concatenated literals, wide literals, constructor arguments, and overloaded equality operators.

## Risks
The main risk is confusing intentional binary strings with suspicious spelling such as `\0x12`, or missing warnings after literal concatenation. Wide literal location reporting is also sensitive.

## Test/Build Signals
Passing means suspicious embedded NUL warnings appear at expected literal columns while valid hex escapes, intentional all-NUL strings, and empty strings remain accepted.
