# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/loop-convert-structured-binding.cpp

## Purpose
This test verifies that `modernize-loop-convert` can generate range-for loops using structured bindings where appropriate.

## Important APIs/Data Structures
- C++17-or-later RUN enables structured bindings.
- `S` provides aggregate-like elements.
- Local `array<T, Size>` fixture provides `begin`/`end` for range iteration.
- Function `f()` contains loops that can expose element fields through structured binding syntax.

## Control Flow
The test creates arrays of structured elements and converts index or iterator loops to range-for forms. The important behavior is preserving field access semantics by generating structured binding declarations when the original loop decomposes elements.

## Dependencies
The file is self-contained and uses `%check_clang_tidy -std=c++17-or-later`.

## Integration Points
It integrates loop-convert with C++17 structured binding syntax, aggregate element types, and fix-it generation for element decomposition.

## Risks
The main risk is producing structured bindings in unsupported language modes, choosing the wrong reference qualification, or failing to preserve accesses to the original fields.

## Test/Build Signals
Passing requires the C++17-or-later run to match expected warnings and structured-binding fix-its.
