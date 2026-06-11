# Research: sources/llvm-project/llvm/include/llvm/Support/SMTAPI.h

Source group: `group-006236-e0573864522b`
Grouped report: `Docs/researches/groups/group-006236-e0573864522b_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/SMTAPI.h`
- Purpose: abstract solver-agnostic SMT interface covering sorts, expressions, solver state, model queries, floating-point/bitvector construction, and statistics.
- Key symbols: abstract bases `SMTSort`, `SMTExpr`, `SMTSolverStatistics`, `SMTSolver`; aliases `SMTSortRef`, `SMTExprRef`, `SMTSolverRef`; factory `CreateZ3Solver()`.
- Dependencies/integration/risk: depends on `APFloat`, `APSInt`, `FoldingSet`, `raw_ostream`, and extensive virtual dispatch; provides a very broad contract for solver backends. Risks: correctness relies on backend implementations honoring subtle semantics for width, signedness, overflow predicates, rounding modes, push/pop, and model interpretation.
