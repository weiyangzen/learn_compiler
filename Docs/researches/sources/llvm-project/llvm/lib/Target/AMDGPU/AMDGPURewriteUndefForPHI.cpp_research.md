# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURewriteUndefForPHI.cpp

Source group: `group-006443-fab085a3de21`
Grouped report: `Docs/researches/groups/group-006443-fab085a3de21_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURewriteUndefForPHI.cpp`
- Purpose: IR pass that replaces certain uniform PHIs merging one real value plus `undef` incoming values in structured divergent control flow, to preserve scalar-register liveness/correctness.
- Core routine: `rewritePHIs(Function&, UniformityInfo&, DominatorTree*)`.
- Matching rule: skips divergent PHIs, searches for a single unique non-undef incoming value, collects undef predecessors excluding loop backedges, requires the defining predecessor terminator to be divergent, and only rewrites if that dominating predecessor dominates the join block and all undef predecessors.
- Rewrite action: replaces all PHI uses with `UniqueDefinedIncoming` and erases the PHI.
- Dependencies: `UniformityAnalysis` and `DominatorTree`; intended only after structurization and `SIAnnotateControlFlow` as documented in the file comment.
- Integration role: supports a backend assumption that such join PHIs may be treated as uniform/scalar, particularly fixing the “pattern B” case where undef would otherwise let the scalar register be clobbered.
- Risks: loop-header join handling is explicitly incomplete and relies on prior CFG shaping; poison handling is mentioned conceptually, but the implementation checks `UndefValue` specifically in the visible code.
- Study notes: the introductory comment is essential here; the actual implementation is small, but the transform only makes sense in the structured-CFG + uniformity-analysis pipeline context.
