# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/ConstraintManager.cpp

Source group: `group-005001-55d3295de755`
Grouped report: `Docs/researches/groups/group-005001-55d3295de755_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/ConstraintManager.cpp`
- Purpose: implements common `ConstraintManager` control flow for assumptions and null checks, leaving solver-specific internals to subclasses.
- Important symbols:
  - `checkNull`: turns a `SymbolRef` into `loc::MemRegionVal` or `nonloc::SymbolVal`, then queries `assumeDual`.
  - `assumeDualImpl`: shared recursion-safe wrapper around assumption lambdas, with `AssumeStack` fixpoint detection and posterior-overconstraint handling.
  - `assumeDual`, `assumeInclusiveRangeDual`, `assume`, `assumeInclusiveRange`.
- Dependencies: `ProgramState`, `MemRegion`, `SVals`, `llvm::scope_exit`.
- Integration role: this is the common safety/contract layer used by concrete constraint managers (range, SMT, simple).
- Risks:
  - recursion prevention returns `{State, State}` on revisiting the same state, so solver implementers must understand the fixpoint semantics.
  - when both true/false branches are infeasible, it returns a duplicated posteriorly-overconstrained state rather than nulls to preserve API expectations.
- Study notes: the API contract around infeasible states is easy to miss and affects checker assumptions about nullability of returned states.
