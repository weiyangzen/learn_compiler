# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonVectorCombine.cpp

Source group: `group-006516-71c5acc15916`
Grouped report: `Docs/researches/groups/group-006516-71c5acc15916_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonVectorCombine.cpp`
Implements `HexagonVectorCombine`, a function pass utility for HVX-oriented IR transformations. It has two major subcomponents: `AlignVectors` for alignment-driven load/store rewriting and `HvxIdioms` for recognizing/rewriting HVX-friendly idioms such as fixed-point multiplies, gather/scatter, and masked memory alignment updates.

Purpose and major structure:
- `HexagonVectorCombine::run()` gates all work on `HST.useHVXOps()` and hidden flags `VAEnabled` / `VIEnabled`.
- `AlignVectors` groups related memory ops by computable pointer deltas, coalesces/moves them, and synthesizes aligned loads/stores with `valign`/`vlalign`.
- `HvxIdioms` pattern-matches IR idioms and replaces them with Hexagon intrinsics/pseudos.

Important configuration:
- `DumpModule`, `VAEnabled`, `VIEnabled`, `VADoFullStores`
- `VAGroupCountLimit`, `VAGroupSizeLimit`, `MinLoadGroupSizeForAlignment`
- `DEFAULT_HVX_VTCM_PAGE_SIZE` hard-coded to `131072`

Key `HexagonVectorCombine` helpers:
- Type/value utilities: `getIntTy`, `getByteTy`, `getBoolTy`, `getConstInt`, `getIntValue`, `isZero`, `isUndef`, `isTrue`, `isFalse`, `getHvxTy`.
- Size/alignment/vector helpers: `getSizeOf`, `getTypeAlignment`, `length`, `splitVectorElements`, `joinVectorElements`.
- IR construction helpers: `insertb`, `vlalignb`, `vralignb`, `concat`, `vresize`, `rescale`, `vlsb`, `vbytes`, `subvector`, `sublo`, `subhi`, `vdeal`, `vshuff`, `createHvxIntrinsic`.
- Analysis helpers: `calculatePointerDifference`, `getNumSignificantBits`, `getKnownBits`, `isSafeToClone`, `isSafeToMoveBeforeInBB`.

`AlignVectors` specifics:
- Builds `AddrGroups` by traversing the dominator tree and using `calculatePointerDifference`.
- `AddrInfo` records instruction, address, value type, existing vs needed alignment, and offset within a group.
- `MoveGroup` represents a co-movable load/store cluster, including dependency clones for upward motion.
- Uses `ByteSpan` to model partially covered byte regions and reconstruct exact semantics from aligned sector loads/stores.
- Handles regular, masked, and HVX-predicated loads/stores; propagates metadata from source memory ops.

`HvxIdioms` specifics:
- Fixed-point multiply matcher `matchFxpMul` and lowerer `processFxpMul` / `processFxpMulChopped`, using HVX intrinsics such as `vmpyhvsrs`, `vmpyewuh`, `vmpyowh_*`, gather/scatter of split words, and multiword arithmetic.
- Gather/scatter recognizers `matchGather`, `matchScatter` and transformers `processVGather`, `processVScatter`.
- Masked load/store alignment improvers `processMLoad`, `processMStore` adjust parameter alignment attributes when analysis proves stronger alignment.
- Uses destination classification `DstQualifier` to reason about how gather results flow.

Dependencies/integration:
- Heavy use of LLVM IR analyses: `AliasAnalysis`, `AssumptionCache`, `DominatorTree`, `ScalarEvolution`, `TargetLibraryInfo`, `KnownBits`, `ValueTracking`, `VectorUtils`.
- Uses `HexagonSubtarget` and `HexagonTargetMachine` to select HVX intrinsics and vector lengths.
- Legacy pass wrapper `HexagonVectorCombineLegacy` wires required analyses and is registered as a `FunctionPass`.

Risks/study notes:
- This file is transformation-heavy and correctness-sensitive: moving/cloning memory-related IR across a block relies on `isSafeToMoveBeforeInBB`, alias checks, and custom metadata propagation.
- Gather/scatter lowering contains several explicit “underimplemented”/“unhandled” cases, especially for destination forms, constant-index materialization via allocas, and VTCM assumptions.
- The code makes strong HVX/VTCM assumptions, including a fixed default VTCM page size and the ability to reinterpret vector layouts via bitcasts/shuffles.
- `AlignVectors` can generate large synthesized IR and depends on subtle byte-lane accounting in `ByteSpan`; this is a prime area for semantic bugs.
- Some comments acknowledge limitations or FIXME behavior, e.g. predicated HVX memory offsets, temporary stack-based materialization for gather/scatter, and lack of support for some vector sizes/forms.
- `HvxIdioms::run()` iterates in reverse and may restart after rewrites/deletion; mutation ordering matters for stability and dead-instruction cleanup.
