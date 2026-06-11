# Research: sources/llvm-project/llvm/lib/CodeGen/ComplexDeinterleavingPass.cpp

Source group: `group-006276-61dee189d845`
Grouped report: `Docs/researches/groups/group-006276-61dee189d845_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/ComplexDeinterleavingPass.cpp`
- Purpose: identifies IR patterns representing complex arithmetic over interleaved vectors, builds a graph of “composite nodes”, and rewrites matched subgraphs into target-supported complex intrinsics or equivalent IR.
- Important symbols: hidden flag `enable-complex-deinterleaving`; `ComplexValue`/`DenseMapInfo`; `ComplexDeinterleavingCompositeNode`; `ComplexDeinterleavingGraph`; legacy and new-pass entry points; recognition helpers such as `identifyPartialMul`, `identifyAdd`, `identifySymmetricOperation`, `identifyReassocNodes`, `identifyDeinterleave`, `identifySplat`, `identifyReductionNodes`, and replacement helpers `replaceNode`/`processReduction*`.
- Dependencies: target hooks from `TargetLowering` (`isComplexDeinterleavingSupported`, `isComplexDeinterleavingOperationSupported`, `createComplexDeinterleavingIR`), `TargetLibraryInfo`, IR pattern matching, vector intrinsics (`vector_interleave/deinterleave`, partial reductions), CFG-local cleanup, and target pass registration.
- Integration role: runs per function, scanning each basic block for factor-2 patterns first and factor-4 only if no changes were made. It acts as a target-gated canonicalizer from scalarized/vector-shuffle complex arithmetic into backend-friendly complex operations.
- Visible matching logic covers fixed-width shuffle masks, deinterleave/interleave intrinsics, splats, complex add/partial multiply rotations, reassociated expressions under FMF `reassoc`, reduction PHIs, predicated selects, and dot-product-like partial reductions.
- Risks: transformation is intentionally conservative. It rejects graphs with outside users, missing deinterleave roots, inconsistent fast-math flags, multiple uses on intermediate muls, unsupported target operations, incompatible types, or ambiguous reductions. The visible code also contains a suspicious `if (!RealShuffle || !ImagShuffle)` branch followed by dereferencing `RealShuffle`/`ImagShuffle`, which would be unsafe if one side were null.
- Study notes: caching is by `ComplexValues`, not by instruction identity alone; replacement is recursive and stores `ReplacementNode` to deduplicate emission. Reduction handling is more invasive than normal roots because it rewrites PHIs, exit reductions, and loop-carried state.
