# Research: sources/llvm-project/llvm/include/llvm/Analysis/PostDominators.h

Source group: `group-006160-c356e51f86f6`
Grouped report: `Docs/researches/groups/group-006160-c356e51f86f6_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/PostDominators.h`
- Purpose: declares post-dominator tree analysis, printer, wrapper pass, and graph traits.
- Important symbols: `PostDominatorTree`, `dominates(const Instruction *, const Instruction *)`, `PostDominatorTreeAnalysis`, `PostDominatorTreePrinterPass`, `PostDominatorTreeWrapperPass`, `createPostDomTree`, `GraphTraits<PostDominatorTree *>`.
- Dependencies: extends `PostDomTreeBase<BasicBlock>` from dominator infrastructure and exposes both old/new PM integration.
- Integration role: standard post-dominance analysis for control-flow reasoning and consumers like must-execute exploration.
- Risks/study notes: instruction-level `dominates` has same-block ordering semantics spelled out here; invalidation is explicit in the new PM result.
