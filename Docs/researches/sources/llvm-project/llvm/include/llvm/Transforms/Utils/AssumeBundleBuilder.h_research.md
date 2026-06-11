# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/AssumeBundleBuilder.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/AssumeBundleBuilder.h`
- Purpose: utilities for turning facts implied by existing IR into `llvm.assume` bundles so later transformations can preserve knowledge after moving/deleting instructions.
- Important symbols/config: global CLI toggle `EnableKnowledgeRetention`; `buildAssumeFromInst`, `salvageKnowledge`, `simplifyRetainedKnowledge`; passes `AssumeSimplifyPass` and `AssumeBuilderPass`.
- Dependencies/integration: tied to `AssumeBundleQueries`, `AssumptionCache`, `DominatorTree`, and `AssumeInst`; intended as a salvage layer around aggressive CFG/IR rewrites.
- Risks/study notes: comments warn that failing to pass `AssumptionCache` can silently stale the cache; cross-block reasoning is optional via `DominatorTree`, so behavior may differ materially depending on analyses supplied.
