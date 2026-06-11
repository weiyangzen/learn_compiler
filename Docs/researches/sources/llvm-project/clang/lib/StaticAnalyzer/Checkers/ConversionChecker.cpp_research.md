# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ConversionChecker.cpp

Source group: `group-004991-f297eea81c58`
Grouped report: `Docs/researches/groups/group-004991-f297eea81c58_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ConversionChecker.cpp`
- Purpose: path-sensitive checker for lossy implicit conversions, focusing on sign loss and integer-to-smaller-integer / integer-to-float precision loss.
- Important symbols: single callback `check::PreStmt<ImplicitCastExpr>`; core helpers `isLossOfSign()`, `isLossOfPrecision()`, `reportBug()`.
- Dependencies: uses `ParentMap` to classify enclosing context, `CheckerContext::isNegative()` / `isGreaterOrEqual()` for symbolic range reasoning, and `llvm::APFloat` to derive exact integer precision of FP formats.
- Integration role: ignores explicit casts, macros, and casts-to-bool; treats assignments, compound assignments, comparisons, returns, and declarations differently to reduce noise.
- Risks: only checks implicit casts visible in the AST; macro-origin conversions are suppressed; negative-magnitude overflow into floating types is explicitly TODO; decisions rely on available path constraints, so unknown values produce fewer warnings.
- Study notes: precision logic computes a `RepresentsUntilExp` threshold for destination types and compares source range width against `1ULL << threshold`; evaluatable constant casts are treated as intentional and skipped.
