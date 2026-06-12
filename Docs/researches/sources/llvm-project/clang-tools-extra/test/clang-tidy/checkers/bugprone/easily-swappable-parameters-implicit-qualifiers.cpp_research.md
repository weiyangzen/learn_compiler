# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/easily-swappable-parameters-implicit-qualifiers.cpp

## Purpose
This focused test verifies combined implicit-conversion and qualifier-mixing diagnostics for `bugprone-easily-swappable-parameters`.

## Important APIs/Data Structures
It contains a single function `numericAndQualifierConversion(int I, const double CD)` that swaps its arguments in the body.

## Control Flow
The function calls itself with reversed parameters, making the implicit conversion scenario concrete.

## Dependencies
It uses `%check_clang_tidy` with `QualifiersMix: 1` and `ModelImplicitConversions: 1`.

## Integration Points
The test exercises the diagnostic path that reports both same-binding-kind notes and implicit conversion notes for qualified arithmetic types.

## Risks
If qualifier mixing and implicit conversion modeling diverge, the checker may miss the combined diagnostic or duplicate confusing notes.

## Test/Build Signals
The `RUN` line configures both relevant options. Expected notes mention that `int` and `const double` accept the same kind of values and may convert both ways.
