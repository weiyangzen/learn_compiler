# Research: sources/llvm-project/libcxx/test/libcxx/type_traits/is_specialization.verify.cpp

## Purpose
Verifies ill-formed uses of private `std::__is_specialization_v` with templates containing non-type parameters are diagnosed.

## Important APIs/Data Structures
`std::__is_specialization_v`, `std::pair`, and `std::array`.

## Control Flow
A single static assertion attempts to compare a `pair` type against `std::array`, expecting compiler errors about template-parameter mismatch or non-type template arguments.

## Dependencies
Requires C++17 or newer and Clang verify diagnostics.

## Integration Points
Complements the compile-pass test by documenting unsupported template shapes for the internal trait.

## Risks
Expected diagnostic alternatives vary across compilers or Clang versions, so the test uses regex alternatives.

## Test/Build Signals
Passing means invalid instantiation fails with an expected diagnostic.
