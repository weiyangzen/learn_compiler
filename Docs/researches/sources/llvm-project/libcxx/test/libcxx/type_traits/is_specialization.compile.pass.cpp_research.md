# Research: sources/llvm-project/libcxx/test/libcxx/type_traits/is_specialization.compile.pass.cpp

## Purpose
Tests private `std::__is_specialization_v` for type-template specializations.

## Important APIs/Data Structures
`<__type_traits/is_specialization.h>`, `std::__is_specialization_v`, `std::pair`, `std::tuple`, and `std::basic_string_view`.

## Control Flow
Static assertions verify positive and negative matches for simple and nested specializations. Cv-qualified and reference-qualified `Tp` are asserted not to count as specializations.

## Dependencies
Requires C++17 or newer; includes string_view, tuple, utility, and `test_macros.h`.

## Integration Points
Covers an internal helper used in template constraints and mandates checks, including `std::expected` tests in this batch.

## Risks
Only supports templates with type parameters; incompatible template shapes are handled by the companion verify test.

## Test/Build Signals
Compile success means specialization detection and cvref behavior are correct.
