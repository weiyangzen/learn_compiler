# Research: sources/llvm-project/llvm/include/llvm/Transforms/Scalar/PartiallyInlineLibCalls.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Scalar/PartiallyInlineLibCalls.h`
Purpose: declares partial inlining of fast libc paths. Key symbols: `PartiallyInlineLibCallsPass`, `run`. Dependencies: function PM. Integration: library-call optimization pass that exposes cheaper inline fast paths to later optimizers. Risks/study notes: profitability and libc-target knowledge are hidden; may be sensitive to `TargetLibraryInfo` internally.
