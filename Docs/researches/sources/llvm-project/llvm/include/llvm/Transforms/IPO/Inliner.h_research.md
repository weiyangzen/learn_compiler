# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/Inliner.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/Inliner.h`
- Purpose: main CGSCC inliner interface plus module wrapper for stateful/advisor-driven inlining pipelines.
- Important symbols: `InlinerPass`, `ModuleInlinerWrapperPass`, `OnlyMandatory`, `LTOPhase`, `OwnedAdvisor`, wrapper constructor parameters (`InlineParams`, `MandatoryFirst`, `InlineContext`, `InliningAdvisorMode`, `MaxDevirtIterations`), and pass-manager composition APIs `getPM`, `addModulePass`, `addLateModulePass`.
- Dependencies/integration: built on `LazyCallGraph`, `CGSCCPassManager`, `InlineAdvisor`, imported-functions inlining statistics, and module/CGSCC PM nesting.
- Risks/study notes: comments explicitly say this new-PM inliner is intentionally simpler than legacy inliners and expects separate DCE/comdat cleanup; the wrapper’s lifetime management for `InlineAdvisor` is a key integration detail.
