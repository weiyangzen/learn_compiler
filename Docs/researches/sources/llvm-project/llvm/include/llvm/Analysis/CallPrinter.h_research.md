# Research: sources/llvm-project/llvm/include/llvm/Analysis/CallPrinter.h

Source group: `group-006157-66d4ecd9bbca`
Grouped report: `Docs/researches/groups/group-006157-66d4ecd9bbca_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/CallPrinter.h`
- Purpose: declares DOT printer/viewer entry points for call graph visualization.
- Important symbols: new-PM passes `CallGraphDOTPrinterPass`, `CallGraphViewerPass`, plus legacy factory helpers `createCallGraphViewerPass()` and `createCallGraphDOTPrinterPass()`.
- Dependencies/integration: module-pass surface only; actual graph formatting lives elsewhere.
- Risks: no behavior contract beyond pass existence, so output expectations must come from implementation.
- Study notes: this header is mostly pass registration API.
