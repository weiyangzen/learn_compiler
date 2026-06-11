# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/AddDiscriminators.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/AddDiscriminators.h`
- Purpose: declares a function pass that adds DWARF path discriminators to IR debug locations so same line/column sites on different CFG paths remain distinguishable.
- Important symbols: `AddDiscriminatorsPass::run(Function&, FunctionAnalysisManager&)`.
- Dependencies/integration: new pass manager only; operates at `Function` granularity and fits into debug-info-preservation / profile-quality pipelines.
- Risks/study notes: header exposes no knobs, so behavior is entirely implementation-driven; study how it updates `PreservedAnalyses` and what debug metadata it mutates.
