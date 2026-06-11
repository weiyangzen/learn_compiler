# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/FatLTOCleanup.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/FatLTOCleanup.h`
- Purpose: required module pass for cleaning IR artifacts that are useful in embedded LTO bitcode but invalid or undesirable for final per-TU codegen in FatLTO.
- Important symbols: `FatLtoCleanup::run(Module &, ModuleAnalysisManager &)`.
- Dependencies/integration: module pass; comments call out `llvm.checked.load` as an example of IR that LTO wants preserved while non-LTO compilation must clean up.
- Risks/study notes: this is pipeline-boundary cleanup; ordering relative to embedding/writing passes matters more than tunable options because the class has none.
