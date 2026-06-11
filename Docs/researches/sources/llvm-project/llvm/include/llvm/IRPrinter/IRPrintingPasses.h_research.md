# Research: sources/llvm-project/llvm/include/llvm/IRPrinter/IRPrintingPasses.h

Source group: `group-006219-d7d5974b9d7c`
Grouped report: `Docs/researches/groups/group-006219-d7d5974b9d7c_research.md`

## `sources/llvm-project/llvm/include/llvm/IRPrinter/IRPrintingPasses.h`
- Purpose: declares new-pass-manager passes for printing LLVM IR at module or function granularity.
- Important symbols: `PrintModulePass` with `OS`, `Banner`, `ShouldPreserveUseListOrder`, `EmitSummaryIndex`; `PrintFunctionPass` with `OS` and `Banner`; both expose `run(...) -> PreservedAnalyses`.
- Dependencies/integration: consumes `PassManager` interfaces and `raw_ostream`; module printing can preserve use-list order, which matters for deterministic textual output/debugging.
- Risks/study notes: output behavior is configurable but implementation is elsewhere; use-list preservation likely trades off against normal canonical ordering/printing defaults.
