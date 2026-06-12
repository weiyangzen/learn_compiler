# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-trailing-return-type-transform-lambdas.cpp

## Purpose
This is the option-matrix test for lambda handling in `modernize-use-trailing-return-type`.

## Important APIs/Data Structures
The source uses lambdas with empty bodies, value returns, parameters, captures, `constexpr`, `mutable`, `noexcept`, pointer returns, nested `std::vector` returns, and template-dependent returns.

## Control Flow
The file runs the checker with `TransformLambdas: all`, `all_except_auto`, and `none`, while `TransformFunctions` is toggled to keep the check active. Positive lambda cases should warn under lambda-transforming modes; an already annotated lambda is a negative case; a normal function is used for the `none` mode.

## Dependencies
The RUN lines use C++11-or-later mode and `-fno-delayed-template-parsing`. Suffixes `ALL`, `NOAUTO`, and `NONE` separate expected diagnostics.

## Integration Points
It tests configuration parsing, lambda return-type deduction, fix-it insertion after lambda declarators, and the interaction between lambda and function transformation options.

## Risks
C++11 cannot spell `auto` as a trailing return in the same way C++14 can for dependent cases, so some diagnostics intentionally lack fixes. Misinterpreting `all_except_auto` can produce noisy or missing warnings.

## Test/Build Signals
Suffix-specific `CHECK-MESSAGES` and `CHECK-FIXES` show which modes diagnose and which produce fix-its. The final function ensures no false config warning when only functions are enabled.
