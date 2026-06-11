# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/LibCallsShrinkWrap.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/LibCallsShrinkWrap.h`
- Purpose: declares a function pass that shrink-wraps library calls.
- Important symbols: `LibCallsShrinkWrapPass`, static `name()`, `run(Function&, FunctionAnalysisManager&)`.
- Dependencies/integration: optional function pass; likely rewrites control flow around libcalls to reduce cold-path overhead.
- Risks/study notes: no knobs are exposed here, so profitability/legality criteria are implementation-defined.
