# Research: sources/llvm-project/llvm/include/llvm/CodeGen/FEntryInserter.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/FEntryInserter.h`
- Purpose: required machine pass declaration for inserting fentry-style instrumentation hooks.
- Important symbols: `FEntryInserterPass::run(MachineFunction &, MachineFunctionAnalysisManager &)`.
- Dependencies/integration: new-PM machine pass, likely target-ABI/tooling relevant for profiling/tracing.
- Risks/study notes: instrumentation placement is ABI-sensitive, but this header exposes only the pass boundary.
