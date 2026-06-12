# Research: sources/llvm-project/clang-tools-extra/clang-tidy/openmp/ExceptionEscapeCheck.h

## Purpose
Declares the OpenMP exception escape check.

## Important APIs/Data Structures
The class stores raw ignored-exception option text and a `utils::ExceptionAnalyzer` tracer, and overrides option, matcher, diagnostic, and language support hooks.

## Control Flow
Control flow begins with constructor analyzer configuration and continues through matcher/check callbacks.

## Dependencies
Depends on `ClangTidyCheck` and `utils/ExceptionAnalyzer.h`.

## Integration Points
Integrated under `openmp-exception-escape` by the OpenMP module.

## Risks
The language gate requires OpenMP, C++, and C++ exceptions, so tests must set all three when expecting diagnostics.

## Test/Build Signals
Build/test signals include option serialization and analyzer linkage.
