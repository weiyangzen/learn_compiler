# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-trailing-return-type-wrong-config.cpp

## Purpose
This test verifies the configuration warning emitted when `modernize-use-trailing-return-type` is disabled for both supported target kinds.

## Important APIs/Data Structures
There is no substantive C++ program body. The significant data is the check configuration: `TransformLambdas: none` and `TransformFunctions: false`.

## Control Flow
The checker is invoked on an otherwise empty file. Because both transformation paths are disabled, it should not analyze declarations and should instead emit a `clang-tidy-config` warning.

## Dependencies
The RUN line uses `%check_clang_tidy` in C++11-or-later mode with the invalid-for-analysis configuration.

## Integration Points
This file tests option validation and user feedback rather than AST matching.

## Risks
Without this warning, users can enable the check with no effective behavior and receive no diagnostics. Over-eager validation could also reject valid configurations where only one target kind is enabled.

## Test/Build Signals
The sole `CHECK-MESSAGES` expectation is the config warning. Any AST diagnostic or missing config warning indicates a regression.
