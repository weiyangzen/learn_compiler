# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/loop-convert-basic.cpp

## Purpose
This is the broad positive coverage test for `modernize-loop-convert`. It verifies conversion of index-based array loops, iterator loops, pseudo-array loops, dependent arrays, const containers, and several historical regression cases to range-based `for` loops.

## Important APIs/Data Structures
- RUN uses `%check_clang_tidy %s modernize-loop-convert %t -- -- -I %S/Inputs/loop-convert`.
- Fixture namespaces include `Array`, `Iterator`, `PseudoArray`, `PR78381`, and `GH109083`.
- Input fixtures from `Inputs/loop-convert` provide container and iterator types such as `S`, `T`, `U`, and dependent containers.
- `CHECK-MESSAGES` and `CHECK-FIXES` validate both diagnostic placement and generated range-for spelling.

## Control Flow
The file starts with raw arrays and pointer-to-array access, moves to iterator loops over custom containers, then pseudo-array indexing and constness cases. Later sections test missing begin/end behavior, dereference-by-value, fundamental types, dependent array bounds, and named regression scenarios.

## Dependencies
It depends on the local `Inputs/loop-convert` headers and the clang-tidy test harness. The test intentionally avoids real standard library containers in favor of compact fixtures.

## Integration Points
This file exercises the loop-convert check's core AST analysis: loop-init recognition, bound matching, index use replacement, iterator dereference replacement, begin/end lookup, const inference, and fix-it synthesis.

## Risks
Potential regressions include unsafe conversion when the index is used independently, wrong reference/value qualifiers, bad handling of pointer-to-array syntax, and invalid fixes for custom iterators. Dependent expressions and regression namespaces guard against previously observed edge failures.

## Test/Build Signals
Passing `%check_clang_tidy` requires all expected range-for rewrites and warnings to match while preserving intentionally untouched loops.
