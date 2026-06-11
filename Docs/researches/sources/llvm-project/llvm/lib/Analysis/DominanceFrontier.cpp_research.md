# Research: sources/llvm-project/llvm/lib/Analysis/DominanceFrontier.cpp

Source group: `group-006252-77ffdf067254`
Grouped report: `Docs/researches/groups/group-006252-77ffdf067254_research.md`

## `sources/llvm-project/llvm/lib/Analysis/DominanceFrontier.cpp`
- Purpose: dominance-frontier analysis implementation plus legacy/new PM wrappers and printer.
- Key symbols:
  - Explicit instantiations of `DominanceFrontierBase<BasicBlock, false/true>`.
  - `DominanceFrontierWrapperPass` legacy pass.
  - `DominanceFrontierAnalysis` and `DominanceFrontierPrinterPass` for new PM.
- Dependencies/integration:
  - Requires `DominatorTree`/`DominatorTreeWrapperPass`.
  - Uses `DominanceFrontierImpl.h` for core algorithm.
- Important behavior:
  - `invalidate` treats preservation of the analysis itself, all function analyses, or `CFGAnalyses` as sufficient to keep results.
  - Legacy wrapper recomputes with `DF.analyze(...)` and preserves all.
- Risks/study notes:
  - This file is mainly pass glue; the real frontier computation is delegated to the impl/header base.
