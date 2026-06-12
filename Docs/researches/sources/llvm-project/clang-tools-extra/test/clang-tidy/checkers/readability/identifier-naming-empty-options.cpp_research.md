# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-naming-empty-options.cpp

## Purpose
This focused clang-tidy test verifies that empty string naming options are accepted and have semantic meaning. It configures `GlobalConstantPrefix` as an empty prefix while requiring ordinary global variables to use `g_`.

## Important APIs/Data Structures
The fixtures are `BadGlobalVariable`, `g_GoodGlobalVariable`, `GoodGlobalConstant`, and `g_IgnoreGlobalConstant`. They represent the two relevant declaration categories: mutable global variables and global constants.

## Control Flow
There is no executable control flow. The checker classifies each top-level declaration, applies the global-variable prefix rule to mutable globals, and applies an empty-prefix rule to constants so constants are not forced to carry `g_`.

## Dependencies
The test depends only on `%check_clang_tidy` and inline YAML-style check options. No headers or helper types are included.

## Integration Points
It integrates with `readability-identifier-naming` option parsing and fix-it generation. This is a regression-style fixture for configuration handling rather than broad naming coverage.

## Risks
A parser or configuration-normalization change could treat an empty option as missing, causing constants to inherit an unintended prefix rule. Conversely, code that assumes non-empty prefixes may generate bad replacements or fail to diagnose globals.

## Test/Build Signals
The `RUN:` line runs `readability-identifier-naming`. The expected signal is one diagnostic for `BadGlobalVariable` and a fix to `g_BadGlobalVariable`, with no warning for the constant declarations.
