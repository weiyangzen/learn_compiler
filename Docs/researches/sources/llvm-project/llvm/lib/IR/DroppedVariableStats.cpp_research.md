# Research: sources/llvm-project/llvm/lib/IR/DroppedVariableStats.cpp

Source group: `group-006349-846b3683606c`
Grouped report: `Docs/researches/groups/group-006349-846b3683606c_research.md`

## `sources/llvm-project/llvm/lib/IR/DroppedVariableStats.cpp`
- Purpose: shared logic for reporting debug variables (`#dbg_value`-style records) dropped by optimization passes.
- Important symbols: `setup`/`cleanup` maintain per-pass stacks; `run` captures before/after `VarID` sets; `calculateDroppedStatsAndPrint` compares sets and emits CSV-like stats to `outs()`.
- Dependencies/integration: uses debug metadata (`DILocalVariable`, `DILocation`, `DIScope`), `Function`, and helper virtuals like `visitEveryInstruction` / `visitEveryDebugRecord` implemented by subclasses.
- Risks: the heuristic only counts a variable as dropped when another instruction remains in a compatible scope/inlining chain; recursive scope walking uses cycle protection via `VisitedScope`; output is side-effecting and global.
- Study notes: `VarID` keys on scope, inlined-at scope, and variable identity; the central judgment logic is `updateDroppedCount`, `isScopeChildOfOrEqualTo`, and `isInlinedAtChildOfOrEqualTo`.
