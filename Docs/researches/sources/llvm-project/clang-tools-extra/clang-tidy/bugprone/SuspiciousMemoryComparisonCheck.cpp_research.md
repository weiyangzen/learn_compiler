# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SuspiciousMemoryComparisonCheck.cpp

## Purpose
Warns about suspicious `memcmp` usage, such as comparing arrays/objects with a size argument that does not match the compared object sizes.

## Important APIs/Data Structures
`SuspiciousMemoryComparisonCheck` is a `ClangTidyCheck`; helper `tryEvaluateSizeExpr` evaluates size expressions and matcher logic binds `memcmp` call arguments. Includes visible here: `SuspiciousMemoryComparisonCheck.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `optional`. Defined functions/methods include `CharUnits::fromQuantity`, `SuspiciousMemoryComparisonCheck::registerMatchers`, `SuspiciousMemoryComparisonCheck::check`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `comparing object representation of non-standard-layout type `; `comparing object representation of type %0 which does not have a `.

## Control Flow
`registerMatchers()` locates `memcmp` calls; `check()` compares evaluated size argument information against operand object sizes and emits diagnostics when the comparison length is suspicious.

## Dependencies
Uses AST matchers, constant expression evaluation, call expressions, type/size information, and clang-tidy diagnostics. Includes visible here: `SuspiciousMemoryComparisonCheck.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `optional`. Defined functions/methods include `CharUnits::fromQuantity`, `SuspiciousMemoryComparisonCheck::registerMatchers`, `SuspiciousMemoryComparisonCheck::check`. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `comparing object representation of non-standard-layout type `; `comparing object representation of type %0 which does not have a `.

## Integration Points
Runs over C/C++ call sites and surfaces likely raw-memory comparison mistakes at compile-analysis time.

## Risks
Dynamic sizes and pointer decay can prevent reliable evaluation; intentional prefix comparisons may look suspicious; macros may obscure source intent.

## Test/Build Signals
Signals include successful constant evaluation, branches for one- and both-side size mismatches, and diagnostics anchored at the `memcmp` call.
