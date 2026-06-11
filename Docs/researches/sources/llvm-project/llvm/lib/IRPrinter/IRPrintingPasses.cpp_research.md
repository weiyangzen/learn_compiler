# Research: sources/llvm-project/llvm/lib/IRPrinter/IRPrintingPasses.cpp

Source group: `group-006354-9f960ea6dc81`
Grouped report: `Docs/researches/groups/group-006354-9f960ea6dc81_research.md`

## `sources/llvm-project/llvm/lib/IRPrinter/IRPrintingPasses.cpp`
- Purpose: implements new-pass-manager printing passes for modules and functions.
- Key symbols: `PrintModulePass`, `PrintFunctionPass`, `run(Module&, ModuleAnalysisManager&)`, `run(Function&, FunctionAnalysisManager&)`; options include `Banner`, `ShouldPreserveUseListOrder`, and `EmitSummaryIndex`.
- Dependencies/integration: uses `llvm::isFunctionInPrintList` and `forcePrintModuleIR()` from print-pass support, `dbgs()` as the default sink, and `ModuleSummaryIndexAnalysis` when summary emission is requested. Both passes return `PreservedAnalyses::all()` because they are observational.
- Risks/study notes: module printing has two modes: full module when `"*"` matches, otherwise selected functions only. `PrintFunctionPass` may print the whole parent module instead of a single function when `forcePrintModuleIR()` is enabled, so consumers need to understand that output volume depends on global print settings.
