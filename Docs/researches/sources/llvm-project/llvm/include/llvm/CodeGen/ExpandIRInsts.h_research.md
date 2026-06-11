# Research: sources/llvm-project/llvm/include/llvm/CodeGen/ExpandIRInsts.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/ExpandIRInsts.h`
- Purpose: IR pass interface for expanding selected IR instructions before later codegen phases.
- Important symbols: `ExpandIRInstsPass` stores `TargetMachine *` and `CodeGenOptLevel`; exposes `run` and `printPipeline`.
- Dependencies/integration: new-PM IR pass, target-aware and optimization-level-aware.
- Risks/study notes: header does not reveal which IR ops are expanded or whether expansion is mandatory vs profitability-based.
