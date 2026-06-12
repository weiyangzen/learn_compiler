# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-override-allow-override-and-final.cpp

## Purpose
This test verifies `modernize-use-override` when both `override` and `final` are allowed together.

## Important APIs/Data Structures
`Base` declares virtual functions, and `Simple` uses combinations of `virtual`, `override`, `final`, `final override`, and missing annotations.

## Control Flow
The check runs with `AllowOverrideAndFinal: true`. It removes redundant `virtual` while preserving both `override` and `final` when they coexist.

## Dependencies
It depends on C++ virtual override analysis and the clang-tidy option that changes how redundant annotations are treated.

## Integration Points
The file targets annotation normalization in derived method declarations and destructor declarations.

## Risks
The check could incorrectly remove `override` when `final` is also present, contrary to the configured policy, or fail to remove redundant `virtual`.

## Test/Build Signals
Passing requires fixes that keep `final override` or `override final` intact and add `override` only where missing.
