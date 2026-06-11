# Research: sources/llvm-project/llvm/include/llvm/Analysis/AssumeBundleQueries.h

Source group: `group-006156-99ca97b5d8b3`
Grouped report: `Docs/researches/groups/group-006156-99ca97b5d8b3_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/AssumeBundleQueries.h`
Purpose: utilities for decoding and querying operand-bundle knowledge attached to `llvm.assume`. Important symbols are `AssumeBundleArg`, `hasAttributeInAssume`, `RetainedKnowledgeKey`, `RetainedKnowledgeMap`, `RetainedKnowledge`, `IgnoreBundleTag`, and the various `getKnowledge*` helpers for operand, use, value, and context-sensitive queries. Dependencies include `IntrinsicInst.h`, `AssumptionCache`, `DominatorTree`, and `DenseMap`. Risks/study notes: `hasAttributeInAssume` is explicitly non-constant-time, `fillMapFromAssume` becomes stale after IR mutation and skips string attributes, and consumers need to interpret `ArgValue`/`IRArgValue` according to the specific attribute kind.
