# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/easily-swappable-parameters-relatedness.cpp

## Purpose
This C++ test verifies suppression of swappable-parameter warnings when parameters are used together in related expressions or equivalent call positions.

## Important APIs/Data Structures
It declares functions `f`, `g`, `h`, overloaded `i`, `std::max`, structs `Tmp` and `Int`, and many functions that compare, return, pass through, or access parameters.

## Control Flow
The control flow is intentionally varied: returns, conditionals, calls, member calls, lambdas, and range-breaking logic demonstrate how related parameter usage suppresses or splits warning ranges.

## Dependencies
The file uses `%check_clang_tidy` with `SuppressParametersUsedTogether: 1`.

## Integration Points
It integrates with use-analysis for same expression, same return pattern, same function and argument index, member access equivalence, overloaded functions, forward declarations, lambdas, and range splitting.

## Risks
The checker is not path-sensitive and deliberately ignores object identity for member calls. This can suppress or emit warnings based on syntactic relation rather than runtime behavior.

## Test/Build Signals
The `RUN` line enables relatedness suppression. Expected warnings remain for unrelated sequences, different call positions, different overloads, and different member functions.
