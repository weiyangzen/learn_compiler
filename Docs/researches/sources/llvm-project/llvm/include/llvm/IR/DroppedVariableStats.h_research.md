# Research: sources/llvm-project/llvm/include/llvm/IR/DroppedVariableStats.h

Source group: `group-006201-4a97a4694ce2`
Grouped report: `Docs/researches/groups/group-006201-4a97a4694ce2_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/DroppedVariableStats.h`
Purpose: base support for collecting and reporting debug-variable drops across optimization passes.

Important symbols/configuration: `VarID` is a tuple of `(scope, inlined-at scope, local variable)` used as a stable debug-variable identity. `DroppedVariableStats` tracks before/after sets per function in nested pass stacks, visited scopes, and inlined-at maps keyed by function name. Core workflow methods are `setup()`, `run()`, `calculateDroppedStatsAndPrint()`, and false-positive filtering via `updateDroppedCount()`.

Dependencies/integration: depends on debug metadata classes (`DIScope`, `DILocalVariable`, `DILocation`, `DebugLoc`) plus `Function`. It is abstract over IR vs MIR through `visitEveryInstruction()` and `visitEveryDebugRecord()`.

Risks: the matching logic is scope- and inline-chain-sensitive, so incorrect population can overcount drops or miss false positives. Stacked state implies nesting/reentrancy concerns when passes invoke other passes.

Study notes: this header mainly defines the state model. The important concept is that “dropped variable” is not just missing `dbg_value`; it is checked against scope/inlining relationships to avoid spurious reports.
