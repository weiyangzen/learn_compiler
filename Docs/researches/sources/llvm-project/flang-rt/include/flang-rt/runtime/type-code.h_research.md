# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/type-code.h

## Purpose

`type-code.h` wraps ISO CFI type codes in a runtime `TypeCode` class that can classify and compare Fortran intrinsic and derived types by category and kind.

## Important APIs/Data Structures

`TypeCode`, `TypeCode(ISO::CFI_type_t)`, `TypeCode(TypeCategory,int)`, `raw()`, `IsValid()`, category predicates, `GetCategoryAndKind()`, and equality operators are central.

## Control Flow

Descriptors and CFI APIs store raw CFI type codes. Runtime code wraps them as `TypeCode`, maps raw codes to Fortran category/kind pairs, and compares semantically so synonymous CFI integer codes can compare equal.

## Dependencies

It depends on common Fortran constants, CFI wrapper definitions, optional support, and `TypeCategory`.

## Integration Points

Descriptors, ISO C binding routines, allocation, reductions, and type-dispatch helpers use this class to bridge public CFI encodings and runtime Fortran categories.

## Risks

CFI permits multiple raw codes for the same Fortran type; direct raw comparison would be wrong. `IsLogical()` intentionally overlaps integer-like CFI encodings, so callers need category-aware interpretation.

## Test/Build Signals

Build signals are successful inclusion in runtime and CFI sources. Tests should cover construction from category/kind, raw-code classification, semantic equality aliases, invalid types, and derived/intrinsic detection.
