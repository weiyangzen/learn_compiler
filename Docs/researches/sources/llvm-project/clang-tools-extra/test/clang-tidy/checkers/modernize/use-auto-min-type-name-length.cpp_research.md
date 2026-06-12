# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-auto-min-type-name-length.cpp

## Purpose
This file tests the `MinTypeNameLength` threshold in `modernize-use-auto` and its interaction with `RemoveStars`. It documents when short type names should remain explicit even if the initializer duplicates the type.

## Important APIs/Data Structures
The fixtures define template functions `foo`, `foo_ptr`, `foo_ref` and wrapper template `P<T>`. The declarations cover scalar types, pointer levels, references, `long` versus `long int`, and template specializations with and without pointer template arguments.

## Control Flow
Four `RUN` lines execute all combinations of `RemoveStars` false/true and `MinTypeNameLength` 0/8. `CHECK-FIXES` suffixes compare whether declarations are rewritten to `auto` or left as explicit types under each threshold.

## Dependencies
The test is self-contained and uses RTTI only because the broader use-auto cast machinery is enabled with `-frtti`. It depends on checker option parsing and type-name length accounting.

## Integration Points
It integrates option-controlled diagnostics with cast initializer matching and declarator rewriting. It also ties length calculation to canonical spellings, pointer stars, references, and template argument text.

## Risks
Threshold accounting can be inconsistent for aliases, compound types, pointer stars, or `long int` spellings. The `RemoveStars` option can further skew apparent type length and replacement spacing.

## Test/Build Signals
The `RUN` lines use check suffixes `0-0`, `0-8`, `1-0`, and `1-8`. Passing requires exact per-configuration fixes showing when `auto` is emitted and when the original declaration remains.
