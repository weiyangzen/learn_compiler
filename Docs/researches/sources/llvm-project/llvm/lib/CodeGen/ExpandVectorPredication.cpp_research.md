# Research: sources/llvm-project/llvm/lib/CodeGen/ExpandVectorPredication.cpp

Source group: `group-006277-51a990bc2a7b`
Grouped report: `Docs/researches/groups/group-006277-51a990bc2a7b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/ExpandVectorPredication.cpp`
- Purpose: expands `llvm.vp.*` intrinsics according to target legalization strategy, either discarding/folding EVL, or converting VP ops into ordinary/masked IR.
- Important symbols/config: `CachingVPExpander` is the core state object; CLI overrides `expandvp-override-evl-transform` and `expandvp-override-mask-transform` force strategies for testing; stats `NumFoldedVL` and `NumLoweredVPOps` count transformations.
- Dependencies: driven by `TargetTransformInfo::getVPLegalizationStrategy`; uses `VPIntrinsic` APIs, reduction identity helpers, `get_active_lane_mask`, masked load/store/gather/scatter builders, and speculation checks.
- Integration role: library-style helper `expandVectorPredicationIntrinsic()` performs per-intrinsic legalization; not a whole-pass file here.
- Risks: `sanitizeStrategy()` is crucial because non-speculatable ops cannot simply drop EVL; conversion support is selective by intrinsic kind, so unsupported VP ops remain unchanged if no lowering path matches.
- Study notes: distinguish two orthogonal transformations: EVL handling (`Legal`/`Discard`/`Convert` into mask) and op handling (`Legal`/`Convert` to non-VP). Memory ops generally become masked ops; arithmetic/comparisons often become ordinary instructions after safe-lane handling.
