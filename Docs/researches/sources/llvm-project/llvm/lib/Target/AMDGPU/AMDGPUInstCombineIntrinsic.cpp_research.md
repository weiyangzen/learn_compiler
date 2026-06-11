# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUInstCombineIntrinsic.cpp

Source group: `group-006435-12be25d07fe5`
Grouped report: `Docs/researches/groups/group-006435-12be25d07fe5_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUInstCombineIntrinsic.cpp`
- Purpose: AMDGPU-specific InstCombine logic for IR intrinsics, especially image/buffer ops, lane/shuffle intrinsics, special floating-point behaviors, compare/vote intrinsics, and packed/matrix operations.
- Important symbols:
  - `modifyIntrinsicCall` is the core helper for remangling/rebuilding overloaded intrinsics while preserving metadata and fast-math flags.
  - `simplifyAMDGCNImageIntrinsic` handles image-specific canonicalizations: `_L -> _LZ`, removing zero `mip`/`bias`/`offset`, D16 result folding, and A16/G16 coordinate narrowing.
  - Lane/shuffle optimization pipeline: `evalLaneExpr`, `tryBuildShuffleMap`, pattern matchers (`matchQuadPermPattern`, `matchRowRotatePattern`, `matchDsSwizzleBitmaskPattern`, etc.), and emitters (`createUpdateDpp`, `createPermlane16`, `createDsSwizzle`, ...), composed by `tryOptimizeShufflePattern`.
  - `simplifyAMDGCNMemoryIntrinsicDemanded` trims load/store vectors and adjusts `dmask` or byte offsets for demanded-element simplification.
  - `GCNTTIImpl::instCombineIntrinsic` is the large dispatcher over AMDGPU intrinsics.
- Dependencies/configuration:
  - Uses `GCNSubtarget` features heavily: D16/A16/G16 images, DPP/DPP8/permlane/ds_swizzle support, wave size, row-share/xmask support, `hasMed3_16`, default component broadcast/zero, etc.
  - Depends on LLVM analyses/utilities: `InstCombiner`, `ValueTracking`, `ConstantFolding`, dominator tree, `PatternMatch`, `DataLayout`.
  - Uses generated tables from `AMDGPUGenSearchableTables.inc` for image dmask intrinsic lookup.
- Integration role: target-specific IR canonicalization and peephole reduction layer. It exposes hardware-aware transforms that generic InstCombine cannot safely perform because they depend on AMDGPU execution semantics.
- Risks:
  - Many transforms rely on subtle hardware semantics: legacy multiply rules, wave-lane uniformity, `EXEC`-masked compare behavior, denormal handling, and DPP/permlane lane legality.
  - Several helpers are intentionally conservative (`isTriviallyUniform`, same-block checks, recursion depth limits), so optimization coverage is incomplete.
  - Memory intrinsic shrinking must preserve special cases like image `dmask == 0`; the code explicitly avoids simplifying those.
  - Some paths mutate existing calls in place (`mutateType`, `setCalledFunction`, operand rewrites), so reasoning about use-def stability matters when extending this file.
- Study notes:
  - This file is both semantic simplifier and hardware-pattern selector; lane shuffle lowering is effectively an IR-level instruction selection pre-pass.
  - The image optimizer here complements, but does not duplicate, `AMDGPUImageIntrinsicOptimizer.cpp`: this file canonicalizes single intrinsics, while the other merges multiple calls.
  - The demanded-elements helpers support both loads and stores; store simplification rewrites the input vector shape rather than result uses.
