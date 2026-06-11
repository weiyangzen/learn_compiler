# Research: sources/llvm-project/clang/unittests/Analysis/FlowSensitive/SolverTest.h

Source group: `group-006112-fc3ffcf1a279`
Grouped report: `Docs/researches/groups/group-006112-fc3ffcf1a279_research.md`

## `sources/llvm-project/clang/unittests/Analysis/FlowSensitive/SolverTest.h`
- Purpose: reusable typed-test suite for any `Solver` implementation.
- Important symbols: `SolverTest<SolverT>` provides `solve()` and an expected `createSolverWithLowTimeout()` specialization hook; matchers `unsat` and `sat(...)` check `Solver::Result`; registered tests cover atoms, negation, conjunction/disjunction, implication, iff, contradiction detection, timeout behavior, and large-but-simple unsat inputs.
- Dependencies/integration: uses `ConstraintContext` and `parseFormulas` from `TestingSupport.h`; concrete solver tests instantiate this suite via `INSTANTIATE_TYPED_TEST_SUITE_P`.
- Risks/study notes: this header is effectively a solver contract. A solver must return stable assignment maps, expose timeout status via `reachedLimit()`, and short-circuit obvious contradictions instead of burning iteration budget. The final include guard comment is mismatched to the filename, which is cosmetic but easy to notice.
