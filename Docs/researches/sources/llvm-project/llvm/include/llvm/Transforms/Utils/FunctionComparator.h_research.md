# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/FunctionComparator.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/FunctionComparator.h`
- Purpose: semantic-ish comparator used by MergeFunctions to determine whether two functions are equivalent enough to share implementation.
- Important symbols: `GlobalNumberState` for stable global ordering across comparisons; `FunctionComparator::compare` and numerous fine-grained comparison helpers for signatures, blocks, constants, values, instructions, types, GEPs, metadata, attrs, and operand bundles.
- Dependencies/integration: depends on a wide swath of IR classes, metadata, atomics, constants, and value numbering; central to deduplication/merging logic.
- Risks/study notes: comments document a conservative total-ordering strategy rather than proof of semantic equivalence; relative numbering of locals/globals is part of correctness, and weak/global-linkage corner cases are explicitly discussed.
