# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ReturnUndefChecker.cpp

Source group: `group-004996-5b37fecc518f`
Grouped report: `Docs/researches/groups/group-004996-5b37fecc518f_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ReturnUndefChecker.cpp`
- Purpose: detects undefined/garbage return values and null references returned from functions.
- Important symbols: `ReturnUndefChecker` hooks `PreStmt<ReturnStmt>`; `emitUndef()` reports undefined returns, `checkReference()` splits state on reference-nullness and reports guaranteed-null reference returns.
- Dependencies: uses `CallEvent::getDeclaredResultType()` to recover the declared return type and bugreporter value tracking for explanation.
- Integration role: this is a lightweight correctness checker layered on core SVal semantics rather than custom state.
- Risks: special-cases `void` returns and block returns with missing declared types, so behavior depends on how sema/AST encode the return expression. Reference checking only fires when nullness is fully constrained.
- Study notes: `emitBug()` centralizes report creation; the interesting design point is that null reference returns are modeled as a path split, not just a direct complaint.
