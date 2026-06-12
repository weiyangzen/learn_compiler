# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/chained-comparison.cpp

## Purpose
This C++ test verifies `bugprone-chained-comparison` across primitive comparisons, overloaded operators, long equality chains, macro-generated expressions, and logical-expression nesting.

## Important APIs/Data Structures
The `Value` struct and `operator==` overload test C++ operator overloading. Several macros generate complete, nested, operator-only, partial, and long comparison chains.

## Control Flow
Functions are flat fixtures. Warning cases demonstrate invalid comparison chaining; no-warning cases show intended logical conjunctions or parenthesized comparison-to-bool expressions.

## Dependencies
The test uses `%check_clang_tidy`, C++98-or-later mode, and `-Wno-error=parentheses`.

## Integration Points
It covers C++ overloaded operators, macro expansion locations, nested binary expressions, and diagnostic rendering of flattened chains.

## Risks
Operator-overload handling can regress independently from built-in comparisons. Macro source ranges are another fragile area because diagnostics must point to call sites while preserving useful chain text.

## Test/Build Signals
The `RUN` line runs the checker in C++98-or-later mode. `CHECK-MESSAGES` lines expect warnings with placeholder chain text like `v0 < v1 < v2`.
