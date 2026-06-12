# Research: sources/llvm-project/clang-tools-extra/clang-tidy/openmp/UseDefaultNoneCheck.h

## Purpose
Declares the OpenMP default-none recommendation check.

## Important APIs/Data Structures
The class has an inline constructor and overrides language support, matcher registration, and diagnostics.

## Control Flow
The header establishes OpenMP-only gating; implementation owns all directive matching.

## Dependencies
Depends on `ClangTidyCheck`.

## Integration Points
Integrated under `openmp-use-default-none` by the OpenMP module.

## Risks
No options are present, so all behavior is hard-coded.

## Test/Build Signals
Build/test signals include OpenMP language gating and module registration.
