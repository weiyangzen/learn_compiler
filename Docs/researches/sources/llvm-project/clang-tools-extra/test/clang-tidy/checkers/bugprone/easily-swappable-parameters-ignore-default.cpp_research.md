# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/easily-swappable-parameters-ignore-default.cpp

## Purpose
This file verifies the default `IgnoredParameterTypeSuffixes` list for `bugprone-easily-swappable-parameters`.

## Important APIs/Data Structures
Namespace `IgnoredTypes` aliases many iterator-like and bool-like names to `A`. Functions `f1` through `f29` use default-ignored suffixes, and `f30` uses `ShouldNotBeIgnored` as a positive control.

## Control Flow
There is no runtime flow. The file is a type-name suffix matrix.

## Dependencies
It uses `%check_clang_tidy` with default check options.

## Integration Points
It integrates with option defaults, suffix matching, qualified type-name spelling, and diagnostic note generation for first and last parameters.

## Risks
Changing default ignored suffixes will alter expected silence. Case sensitivity and underscore variants are important because the matrix intentionally covers many spellings.

## Test/Build Signals
The `RUN` line runs the checker with no custom config. Only `f30` is expected to warn.
