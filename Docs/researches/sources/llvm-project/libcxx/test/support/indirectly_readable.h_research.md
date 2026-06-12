# Research: sources/llvm-project/libcxx/test/support/indirectly_readable.h

## Purpose
Defines a minimal indirectly-readable probe whose `value_type` and reference type differ but share a declared common reference, enabling iterator concept tests.

## Important APIs/data structures
`Common<Token>` is the common base marker. `T1<Token>` and `T2<Token>` derive from it. Specializations of `std::basic_common_reference` map `T1<Token>` and `T2<Token>` in either order to `Common<Token>`. `IndirectlyReadable<Token>` exposes `value_type = T1<Token>` and `operator*` returning `T2<Token>&`.

## Control flow
There is no runtime implementation for dereference; the declaration is enough for concept and type-trait checks.

## Dependencies
Uses `<type_traits>` and specializes `std::basic_common_reference`.

## Integration points
Used by iterator and ranges concept tests to verify `indirectly_readable` requirements involving `iter_value_t`, reference type, and common-reference relationships.

## Risks
The dereference operator is declared but not defined, so this type is for unevaluated or compile-time concept checks rather than runtime dereference.

## Test/build signals
Static concept results are the relevant signal. Link failures indicate a test accidentally evaluated `operator*`.
