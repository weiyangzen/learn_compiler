# Research: sources/llvm-project/flang-rt/unittests/Runtime/Derived.cpp

## Purpose
Tests derived-type and polymorphic type inquiry runtime APIs for simple intrinsic and unlimited-polymorphic descriptor cases.

## Important APIs/data structures
Uses `Descriptor::Create`, `TypeCode`, descriptor raw `elem_len` and `type` fields, and public runtime APIs `RTNAME(SameTypeAs)` and `RTNAME(ExtendsTypeOf)`.

## Control flow
The tests create pointer or allocatable scalar descriptors for integer, real, and `CLASS(*)`-like values represented by `CFI_type_other` with zero element length. They compare descriptors against themselves and each other to verify same-type and extends-type results for supported cases.

## Dependencies
Depends on GoogleTest, runtime descriptor internals, runtime tools, and public derived API declarations.

## Integration points
Included in `RuntimeTests`; validates runtime support for lowered `SAME_TYPE_AS` and `EXTENDS_TYPE_OF` queries.

## Risks
The coverage is intentionally narrow and mostly intrinsic/unlimited-polymorphic; real derived-type inheritance metadata is not deeply exercised here.

## Test/build signals
Passes when self-comparison succeeds and mismatched intrinsic or unlimited-polymorphic descriptors report false as expected.
