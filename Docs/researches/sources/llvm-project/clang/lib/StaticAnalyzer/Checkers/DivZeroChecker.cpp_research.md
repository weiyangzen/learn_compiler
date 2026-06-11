# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DivZeroChecker.cpp

Source group: `group-004991-f297eea81c58`
Grouped report: `Docs/researches/groups/group-004991-f297eea81c58_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DivZeroChecker.cpp`
- Purpose: detects definite division/remainder by zero and a taint-specialized “possibly zero” variant.
- Important symbols: `DivZeroChecker` is a `CheckerFamily<check::PreStmt<BinaryOperator>>`; frontends are `DivideZeroChecker` and `TaintedDivChecker`; helpers `reportBug()` and `reportTaintBug()` build differentiated reports.
- Dependencies: `ConstraintManager::assumeDual()` for zero/nonzero splitting, taint API `getTaintedSymbols()`, bugreporter value tracking, and common bug categories.
- Integration role: handles `/`, `%`, `/=`, `%=` on scalar RHS. Definite zero emits a normal error; symbolic maybe-zero with tainted denominator emits a taint-category warning but continues analysis on the nonzero state.
- Risks: undefined denominator values are intentionally delegated elsewhere; only tainted maybe-zero gets a warning, so untainted uncertain-zero paths are silently pruned to nonzero for progress.
- Study notes: `getDenomExpr()` pulls the RHS expression from the `PreStmt` node for value tracking; the two user-facing checkers share one backend.
