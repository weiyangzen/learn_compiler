# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-trailing-return-type-transform-lambdas-cxx14.cpp

## Purpose
This test verifies lambda return-type transformations in C++14 mode, where generic lambdas and deduced `auto` trailing returns are available.

## Important APIs/Data Structures
It includes `<string>` and `<vector>`, and uses a generic lambda plus a function template containing lambdas returning dependent template values and integers.

## Control Flow
Each lambda omits an explicit return type. The checker should diagnose and add `-> auto` where the return type is dependent or generic, preserving lambda parameters and bodies.

## Dependencies
The test runs `%check_clang_tidy` in C++14-or-later mode with `-fno-delayed-template-parsing`.

## Integration Points
The file complements the C++11 lambda test by showing where C++14 can emit fix-its for dependent lambda return types that C++11 cannot spell with `auto`.

## Risks
Dependent lambdas inside templates can be misclassified as concrete return types or skipped. Bad insertion points can break lambda introducer, parameter, and body syntax.

## Test/Build Signals
`CHECK-MESSAGES` confirms diagnostics and `CHECK-FIXES` requires `-> auto` in all three tested lambda forms.
