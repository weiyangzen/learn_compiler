# Research: sources/llvm-project/llvm/include/llvm/CodeGen/DwarfEHPrepare.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/DwarfEHPrepare.h`
- Purpose: declares an IR pass that rewrites exception-handling IR into a form suitable for codegen when using DWARF EH.
- Important symbols: `DwarfEHPreparePass` stores a `TargetMachine` pointer and exposes `run(Function &, FunctionAnalysisManager &)`.
- Dependencies/integration: new-PM IR pass, target-aware through `TargetMachine`; sits before machine lowering.
- Risks/study notes: header only shows wiring; actual EH transformations, legality conditions, and preserved analyses are elsewhere.
