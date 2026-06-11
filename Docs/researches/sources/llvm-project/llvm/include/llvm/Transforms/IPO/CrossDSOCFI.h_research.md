# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/CrossDSOCFI.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/CrossDSOCFI.h`
- Purpose: declares a pass that externalizes CFI bitsets as a `__cfi_check` entry point for cross-DSO control-flow integrity.
- Important symbols: `CrossDSOCFIPass::run(Module &, ModuleAnalysisManager &)`.
- Dependencies/integration: module pass in IPO pipeline; comments tie it directly to `llvm.bitset` metadata consumption and cross-DSO CFI runtime expectations.
- Risks/study notes: ABI-sensitive because it materializes a well-known symbol; correctness depends on complete bitset export and target/runtime agreement.
