# Research: sources/llvm-project/clang/lib/Analysis/FlowSensitive/WatchedLiteralsSolver.cpp

Source group: `group-004847-b17de20714d4`
Grouped report: `Docs/researches/groups/group-004847-b17de20714d4_research.md`

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/WatchedLiteralsSolver.cpp`
- Purpose: SAT solver backend for dataflow formulas using a watched-literals style propagation/search loop.
- Important symbols: `WatchedLiteralsSolverImpl` stores CNF, watched lists (`WatchedHead`, `NextWatched`), decision stack (`LevelVars`, `LevelStates`), ternary assignments, and `ActiveVars`; `solve()` performs unit propagation, decisions, backtracking, and returns `Solver::Result` with remaining iteration budget.
- Dependencies/integration/risk/study notes: depends on `buildCNF`, `Formula`, `CNFFormula`, and `Solver`; it mutates clause literal order to maintain the “watched literal is first” invariant and uses many asserts to protect internal consistency; risks are heuristic decision quality, timeout sensitivity via `MaxIterations`, and reliance on CNF construction correctness rather than clause learning/CDCL sophistication.
