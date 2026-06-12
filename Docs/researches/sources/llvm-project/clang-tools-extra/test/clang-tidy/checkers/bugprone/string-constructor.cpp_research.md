# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/string-constructor.cpp

## Purpose
This is the core fixture for `bugprone-string-constructor`. It checks suspicious `std::basic_string` and `std::basic_string_view` construction: swapped count/character arguments, zero or negative lengths, oversized lengths, lengths beyond string literals, invalid positions, and construction from null.

## Important APIs/Data Structures
Local `std::allocator`, `std::char_traits`, `std::basic_string`, `std::basic_string_view`, `string`, `wstring`, `string_view`, and `wstring_view` shims provide constructor overloads. Global `kText`, `kText2`, and `kText3` cover literal pointer, array, and external array inputs.

## Control Flow
Functions `Test`, `TestView`, `TestUnsignedArguments`, `StringFromZero`, `StringViewFromZero`, `TestExplicitAllocator`, `Valid`, and a dependent-template namespace enumerate suspicious and valid constructor forms. Each diagnostic is attached directly to the constructor expression.

## Dependencies
The file depends on `%check_clang_tidy`; all standard-like string APIs are declared locally. FileCheck also verifies fix-its for swapped arguments.

## Integration Points
The fixture validates overload classification, literal-size reasoning, signed and unsigned integer evaluation, null pointer constants, allocator-aware constructors, return conversions, and instantiation-dependent expressions.

## Risks
False positives are likely around embedded NUL literals, concatenated literals, external arrays with unknown size, and dependent expressions. Fix-its must preserve allocator arguments and wide character spelling.

## Test/Build Signals
Passing means every expected warning and selected fix-it matches while valid string and string-view constructions remain silent.
