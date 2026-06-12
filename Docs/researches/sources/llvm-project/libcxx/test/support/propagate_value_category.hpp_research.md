# Research: sources/llvm-project/libcxx/test/support/propagate_value_category.hpp

## Purpose
Implements type utilities for detecting, applying, and propagating cv-reference value categories in C++11-and-newer tests.

## Important APIs/Data Structures
Defines `ValueCategory` flags, bitwise operators, `getReferenceQuals`, `getCVQuals`, `getValueCategory`, `ApplyValueCategory`, `ApplyValueCategoryT`, `PropagateValueCategory`, `PropagateValueCategoryT`, and `ValueCategoryCast`.

## Control Flow
Compile-time trait functions map a type to cv and reference flags. `ApplyValueCategory` conditionally adds cv and reference qualifiers and offers cast overloads for lvalue, rvalue, and unqualified categories.

## Dependencies
Depends on `test_macros.h` and `<type_traits>`, and errors before C++11.

## Integration Points
Used by forwarding, tuple-like, optional-like, and ranges tests that need to prove an expression preserves value category and cv-qualification.

## Risks
Invalid category combinations are rejected by `static_assert`. `ValueCategoryCast` depends on correct use of forwarding references in the calling test.

## Test/Build Signals
Inline `static_assert`s validate category extraction and composition during compilation.
