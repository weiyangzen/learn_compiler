# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/standalone-empty.cpp

## Purpose
This fixture validates `bugprone-standalone-empty`, which warns when code calls `empty()` or `std::empty`/`absl::empty` and ignores the boolean result. It also checks when the diagnostic can suggest `clear()`.

## Important APIs/Data Structures
The test defines mock `std::vector*`, `absl::string*`, `base::*`, and `qualifiers::*` types with combinations of `empty`, `clear`, return types, parameters, data members, base-class `clear`, and cv-qualified member functions. Free `empty` functions in `std`, `absl`, `base`, `qualifiers`, `test`, and `test_no_args` exercise lookup paths.

## Control Flow
Test functions cover member calls, qualified calls, unqualified ADL calls, returned values, casts to void, conditions, loop clauses, switch expressions, statement expressions, inherited `clear`, cv-qualified receivers, and calls inside/outside template implementations.

## Dependencies
The only external dependency is `%check_clang_tidy`; all library types are local shims. FileCheck comments assert warnings and fix-it replacements such as `v.clear();`.

## Integration Points
This fixture stresses result-use analysis, name lookup, ADL, fix-it construction, base-class member discovery, qualifier compatibility, and avoiding warnings when `empty()` is used as a value.

## Risks
The check can easily over-warn in conditions or return statements, or propose invalid `clear()` calls when signatures, cv-qualifiers, or data members do not match. Template-member context is also a false-positive risk.

## Test/Build Signals
Passing means clang-tidy emits warnings only for ignored emptiness checks and emits `clear()` fix-its only where a callable zero-argument `clear` is available on the receiver.
