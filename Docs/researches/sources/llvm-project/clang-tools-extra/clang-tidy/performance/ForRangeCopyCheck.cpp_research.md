# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/ForRangeCopyCheck.cpp

## Purpose
Implements `performance-for-range-copy`, diagnosing expensive copies of range-for loop variables and suggesting references where safe.

## Important APIs/Data Structures
Important APIs include options `WarnOnAllAutoCopies` and `AllowedTypes`, fix-it utilities, `utils::type_traits::isExpensiveToCopy`, `ExprMutationAnalyzer`, and helper `isReferenced`.

## Control Flow
Matcher finds range-for loop variables that are not references/pointers/allowed types and not initialized through known conversion/value-return patterns. `check` skips macros, first handles expensive const-value copies, then handles mutable copies used only as const references.

## Dependencies
Depends on AST matchers, clang analysis `ExprMutationAnalyzer`, local matcher/options/fix-it/type-trait utilities.

## Integration Points
Integrated as a C++11 performance check with configurable aggressiveness and allowed-type regexes.

## Risks
Risks include expensive-copy heuristics, mutation-analysis limitations, unused-variable warning avoidance, and false negatives for conversion-heavy iterators.

## Test/Build Signals
Tests should cover const and non-const loop variables, auto option behavior, allowed types, expensive and cheap types, mutation detection, structured binding references, and macro suppression.
