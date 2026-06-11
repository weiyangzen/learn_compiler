# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/ElimAvailExtern.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/ElimAvailExtern.h`
- Purpose: declares a pass that converts available-externally definitions into declarations.
- Important symbols: `EliminateAvailableExternallyPass::run(Module &, ModuleAnalysisManager &)`.
- Dependencies/integration: simple module pass; useful after importing/inlining when bodies are no longer needed in the current TU.
- Risks/study notes: changes definition/declaration status only, so symbol/liveness users downstream need to expect bodies disappearing.
