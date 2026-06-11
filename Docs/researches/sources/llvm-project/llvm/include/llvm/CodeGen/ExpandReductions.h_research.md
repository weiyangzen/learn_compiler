# Research: sources/llvm-project/llvm/include/llvm/CodeGen/ExpandReductions.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/ExpandReductions.h`
- Purpose: IR pass declaration for lowering/expanding reduction intrinsics.
- Important symbols: `ExpandReductionsPass` is optional and exposes `run(Function &, FunctionAnalysisManager &)`.
- Dependencies/integration: new-PM IR pass used during codegen preparation.
- Risks/study notes: no visible policy on which reductions remain target-specific vs get scalar/vector-expanded; implementation required for legality/profitability details.
