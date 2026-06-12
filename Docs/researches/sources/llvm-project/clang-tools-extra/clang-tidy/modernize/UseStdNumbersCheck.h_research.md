# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseStdNumbersCheck.h

## Purpose
Declares the C++20 `UseStdNumbersCheck` that recommends `<numbers>` constants for literals and formulas.

## Important APIs/Data Structures
The class owns an `IncludeInserter`, the raw `DiffThresholdString`, and parsed `double DiffThreshold`.

## Control Flow
The header exposes matcher, check, preprocessor callback, option storage, language gate, and source-spelled traversal hooks.

## Dependencies
Depends on `ClangTidyCheck` and `utils/IncludeInserter.h`.

## Integration Points
Integrated with clang-tidy option plumbing for `IncludeStyle` and `DiffThreshold`.

## Risks
Configuration parsing happens in the constructor, so invalid thresholds must be diagnosed early and replaced with a safe default.

## Test/Build Signals
Build/test signals include C++20 language gating, include insertion, and option serialization.
