# Research: sources/llvm-project/llvm/include/llvm/CodeGen/FinalizeISel.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/FinalizeISel.h`
- Purpose: required machine pass declaration for finalizing instruction selection output.
- Important symbols: `FinalizeISelPass::run(MachineFunction &, MachineFunctionAnalysisManager &)`.
- Dependencies/integration: new-PM machine pass placed after instruction selection.
- Risks/study notes: header is only a pipeline hook; actual finalization tasks are not visible here.
