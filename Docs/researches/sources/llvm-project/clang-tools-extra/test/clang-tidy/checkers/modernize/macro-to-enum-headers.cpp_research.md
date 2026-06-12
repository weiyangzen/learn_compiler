# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/macro-to-enum-headers.cpp

## Purpose
This test verifies `modernize-macro-to-enum` diagnostics and fixes for the main file while also checking multiple headers through `-check-header`.

## Important APIs/Data Structures
- RUN uses C++14-or-later and checks three headers from `Inputs/macro-to-enum`.
- `HEADER_MAIN` is a main-file macro expected to become an anonymous enum enumerator.
- The included `modernize-macro-to-enum.h` triggers additional header-side coverage.

## Control Flow
The test first validates conversion of a main-file macro, then includes a header so the same check can process header files selected by `-check-header`. The check groups eligible integral macro definitions into enum declarations.

## Dependencies
It depends on `Inputs/macro-to-enum/modernize-macro-to-enum.h`, `modernize-macro-to-enum2.h`, and `modernize-macro-to-enum3.h`, plus `-fno-delayed-template-parsing`.

## Integration Points
This integrates macro-to-enum with clang-tidy header checking, include paths, and fix-it generation across main and header files.

## Risks
Header filtering regressions could skip eligible macros or rewrite headers unexpectedly. Grouping must remain correct when macros come from included files.

## Test/Build Signals
The RUN block passes if `HEADER_MAIN` and selected header macros produce the expected warnings and enum fix-its.
