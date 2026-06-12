# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/not-null-terminated-result-value-dependent-crash.cpp

## Purpose
This C++ regression test ensures `bugprone-not-null-terminated-result` does not crash on value-dependent expressions inside templates.

## Important APIs and Data Structures
The central data structure is `template<size_t N> class ValueDependentClass`. Its `copyData` method forms a `Src` pointer from `this` and calls `memcpy(Dst, Src, 32)`.

## Control Flow
The test instantiates `ValueDependentClass<42>` under C++17-or-later. It expects no diagnostics; the behavioral point is that the checker must not call integer evaluation APIs on a value-dependent source expression in a way that crashes.

## Dependencies
It depends on `not-null-terminated-result-cxx.h`, template instantiation, and the check's handling of dependent expressions.

## Integration Points
It integrates crash-regression coverage into the clang-tidy suite for this checker.

## Risks
The risk is reintroducing eager `EvaluateAsInt()`-style evaluation on dependent AST nodes, which would fail even when no diagnostic should be produced.

## Test/Build Signals
Signals are `%check_clang_tidy` success and the `expected-no-diagnostics` contract.
