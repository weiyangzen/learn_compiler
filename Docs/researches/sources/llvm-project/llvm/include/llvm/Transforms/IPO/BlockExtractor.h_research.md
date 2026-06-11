# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/BlockExtractor.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/BlockExtractor.h`
- Purpose: declares a module pass that extracts specified `BasicBlock` groups into separate functions, mainly as an IPO/code-extraction utility.
- Important symbols: `BlockExtractorPass`, constructor taking `std::vector<std::vector<BasicBlock *>> &&GroupsOfBlocks` plus `EraseFunctions`; private state stores both inputs for `run(Module &, ModuleAnalysisManager &)`.
- Dependencies/integration: depends on `llvm/IR/PassManager.h`; consumes raw `BasicBlock *` pointers, so callers must already have identified stable block groups in the current module.
- Risks/study notes: pointer-based API implies lifetime/order sensitivity; `EraseFunctions` suggests destructive cleanup after extraction, so downstream passes must tolerate removed/orphaned functions.
