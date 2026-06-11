# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/CodeExtractor.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/CodeExtractor.h`
- Purpose: outlines a region of basic blocks into a standalone function, replacing the region with a call and plumbing inputs/outputs/allocas/lifetimes.
- Important symbols/config: `CodeExtractorAnalysisCache` caches allocas/clobber info; `CodeExtractor` constructor has many policy switches (`AggregateArgs`, BFI/BPI/AC, varargs, alloca handling, allocation/deallocation placement, suffix, zero-AS aggregate args, force-void-single-output); main APIs are `isEligible`, `findInputsOutputs`, `findAllocas`, `extractCodeRegion`.
- Dependencies/integration: depends on CFG dominance, BFI/BPI, assumption cache, `IRBuilder`, alloca/lifetime analysis, and outlined function construction/body emission/replacer-call insertion.
- Risks/study notes: header explicitly says only `extractCodeRegion` preserves the analysis cache; eligibility around varargs and allocas is nuanced; control-flow normalization may split returns and sever PHIs, so this is a high-impact transform.
