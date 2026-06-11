# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAG.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAG.cpp`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAG.cpp/chunk-d80948323e7e-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAG.cpp/chunk-d80948323e7e-00002-of-00003_research.md` |
| 3 | 524288-572873 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAG.cpp/chunk-d80948323e7e-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d80948323e7e-00001-of-00003`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAG.cpp` chunk 00001/00003

**Purpose:** This chunk implements foundational `SelectionDAG` behavior for LLVM CodeGen: SDNode uniquing/CSE, node allocation/deallocation, constants, vector shuffles/splats, simple DAG folding, known-bits/sign-bits/range reasoning, undef/poison reasoning, FP-class queries, and many helpers in the `ISD` namespace.

**Important symbols/configuration:**
- Command-line options:
  - `enable-memcpy-dag-opt`
  - `ldstmemcpy-glue-max`
  - `has-predecessor-max-steps`
- Core lifecycle/CSE helpers:
  - `SelectionDAG::InsertNode`
  - `RemoveDeadNodes`, `RemoveDeadNode`, `DeleteNode`, `DeallocateNode`
  - `RemoveNodeFromCSEMaps`, `AddModifiedNodeToCSEMaps`
  - `FindModifiedNodeSlot`, `FindNodeOrInsertPos`
  - `AddNodeID*` helpers and `AddNodeIDCustom`
- Constant and address constructors:
  - `getConstant`, `getSignedConstant`, `getAllOnesConstant`
  - `getConstantFP`
  - `getGlobalAddress`, `getFrameIndex`, `getJumpTable`, `getConstantPool`
  - `getExternalSymbol`, `getTargetExternalSymbol`, `getMCSymbol`
- Type/cast/boolean helpers:
  - `getFPExtendOrRound`, `getStrictFPExtendOrRound`
  - `getAnyExtOrTrunc`, `getSExtOrTrunc`, `getZExtOrTrunc`
  - `getBoolConstant`, `getZeroExtendInReg`, VP variants
- Vector helpers:
  - `ISD::isConstantSplatVector*`
  - `getVectorShuffle`, `getCommutedVectorShuffle`
  - `getStepVector`, `getElementCount`, `getTypeSize`
  - `FoldBUILD_VECTOR`, `foldCONCAT_VECTORS`
- Analysis helpers:
  - `computeKnownBits`
  - `ComputeNumSignBits`, `ComputeMaxSignificantBits`
  - `computeConstantRange*`
  - `computeOverflowFor*`
  - `isKnownNeverZero`, `isKnownNeverNaN`, `computeKnownFPClass`
  - `isGuaranteedNotToBeUndefOrPoison`, `canCreateUndefOrPoison`

**Dependencies:** This file is deeply tied to LLVM CodeGen and IR infrastructure. It includes `SelectionDAG.h`, `SelectionDAGNodes.h`, `TargetLowering.h`, `MachineFunction.h`, `MachineFrameInfo.h`, `MachineMemOperand.h`, `RuntimeLibcallUtil.h`, `ValueTypes.h`, `KnownBits`, `KnownFPClass`, `APInt`, `APFloat`, `ConstantRange`, debug metadata, target data layout, and VP intrinsic definitions through `llvm/IR/VPIntrinsics.def`.

**Integration role:** `SelectionDAG` is the mutable DAG IR used during instruction selection/lowering. This chunk supplies much of the canonical construction path: callers request nodes through `getNode`/specific factory helpers, and this code folds trivial cases, interns structurally equivalent nodes via `FoldingSet`, tracks debug info, and asks `TargetLowering` for target-specific legality, boolean representation, vector behavior, known bits, FP class, and target-node answers.

**Risks and invariants:**
- CSE identity depends on `AddNodeIDCustom`; missing fields for a node kind can incorrectly merge distinct DAG nodes.
- Memory nodes include memory VT, subclass data, address space, and MMO flags in CSE IDs, but not all metadata/range details are visibly included here.
- Debug locations are deliberately weakened for shared constants and updated for earlier IR order; incorrect changes could degrade stepping/debug experience.
- Vector scalable handling is intentionally conservative in several paths; many fixed-vector algorithms explicitly bail for scalable vectors.
- Undef/poison handling is subtle. `FREEZE`, shift bounds, poison-generating flags, `ABS_MIN_POISON`, vector shuffle undef lanes, and assertion nodes all have special semantics.
- Known-bits/sign-bits recursion is capped by `MaxRecursionDepth`; callers must tolerate conservative unknown results.
- Endianness matters in vector bitcasts and expanded vector constants.
- `DeallocateNode` sets `NodeType` to `DELETED_NODE` after allocator removal and invalidates debug/extra info; users must not retain stale node assumptions.

**Study notes:**
- Read node construction through the CSE path first: `getNode`/factory method -> `AddNodeIDNode` -> `FindNodeOrInsertPos` -> allocation -> `InsertNode`.
- `TargetLowering` is the main extension point. Many generic queries fall back to target hooks for target opcodes and intrinsics.
- `computeKnownBits` and `ComputeNumSignBits` are central value-tracking utilities reused by folding, overflow checks, power-of-two checks, zero checks, and poison analysis.
- Vector reasoning uses demanded-element masks; scalable vectors commonly use a one-bit mask representing all lanes.
- Constant creation for illegal vector element types may promote or expand elements before producing splats/build-vectors, so apparent constants may become DAG structure rather than leaf constants.

### Chunk 2: `chunk-d80948323e7e-00002-of-00003`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAG.cpp`

This chunk is core SelectionDAG construction and canonicalization code. It implements many `SelectionDAG::getNode` overloads, folds common DAG patterns at creation time, uniques nodes through `CSEMap`, builds memory and atomic SDNodes, lowers memory intrinsics, mutates/rewrites DAG nodes, and preserves debug/divergence metadata during replacement.

Important symbols and behavior:
- `FoldValue`, `FoldValueWithUndef`, `FoldConstantArithmetic`, `foldConstantFPMath`, and `FoldConstantBuildVector` perform scalar/vector constant folding for integer, FP, splat/build-vector, bitcast, `SETCC`, `FMA`, shifts, reductions, `STEP_VECTOR`, and symbol-offset arithmetic.
- `getNode(...)` overloads validate type contracts, canonicalize commutative operands, fold identity/undef/poison cases, simplify vector insert/extract/subvector operations, handle `i1` arithmetic lowering to logical ops, and memoize non-glue nodes.
- `canonicalizeCommutativeBinop`, `simplifySelect`, `simplifyShift`, and `simplifyFPBinop` encode local DAG canonical forms.
- Memory lowering helpers include `getMemcpyLoadsAndStores`, `getMemmoveLoadsAndStores`, `getMemsetStores`, `getMemsetValue`, `getMemsetStringVal`, and public `getMemcpy`, `getMemmove`, `getMemset`, plus atomic variants.
- Memory node builders include `getLoad`, `getStore`, `getExtLoad`, `getTruncStore`, indexed forms, VP load/store forms, strided VP forms, masked load/store/gather/scatter/histogram, and FP environment memory nodes.
- `getAtomic`, `getAtomicCmpSwap`, and `getAtomicLoad` construct atomic SDNodes with memory type, MMO metadata, and CSE profile data.
- DAG mutation APIs include `UpdateNodeOperands`, `MorphNodeTo`, `SelectNodeTo`, `mutateStrictFPToFP`, `getMachineNode`, and subregister convenience constructors.
- Debug preservation is handled by `getDbgValue*`, `transferDbgValues`, `salvageDebugInfo`, `AddDbgValue`, and `AddDbgLabel`.
- Replacement and graph maintenance are handled by `ReplaceAllUsesWith`, `ReplaceAllUsesOfValueWith`, `ReplaceAllUsesOfValuesWith`, `makeEquivalentMemoryOrdering`, divergence propagation, and topological ordering.
- Utility predicates include null/all-ones/one/min-signed checks, splat constant detection, bitcast/truncate/subvector peeking, identity-element testing, and `MemSDNode` memory property summarization.

Key dependencies visible here:
- LLVM DAG types: `SDValue`, `SDNode`, `SDVTList`, `EVT`, `MVT`, `ISD::*`, `SDNodeFlags`.
- Constant math: `APInt`, `APFloat`, `APIntOps`, `KnownBits`.
- Target integration: `TargetLowering`, `TargetSubtargetInfo`, `TargetRegisterInfo`, `TargetOpcode`, `RTLIB`, libcall lowering.
- Machine memory modeling: `MachineFunction`, `MachineFrameInfo`, `MachineMemOperand`, `MachinePointerInfo`, `AAMDNodes`, `BatchAAResults`.
- IR/debug metadata: `CallInst`, `Function`, `PointerType`, `DIExpression`, `DIVariable`, `DILabel`, `DebugLoc`.
- CSE/allocator infrastructure: `FoldingSetNodeID`, `FindNodeOrInsertPos`, `Allocator`, `CSEMap`.

Integration role:
- This is the factory and canonicalization layer for SelectionDAG nodes. Most clients call `getNode`, `getLoad`, `getStore`, memory intrinsic helpers, or machine-node builders rather than allocating nodes directly.
- It bridges IR-level semantics into target-aware DAG nodes using `TargetLowering`, `DataLayout`, libcall availability, address-space rules, alignment inference, and target memory-op lowering policy.
- It also enforces DAG invariants: type legality assertions, CSE uniqueness, chain/glue behavior, memory metadata refinement, debug value preservation, divergence propagation, and topological ordering.

Risks and sharp edges:
- Undef vs poison semantics are encoded case-by-case; mistakes here can silently change optimization legality.
- `getNode` folds aggressively during construction, so adding a new opcode rule can affect many lowering paths.
- Glue-producing nodes intentionally skip CSE; memory nodes include detailed MMO/profile data to avoid incorrect merging.
- Volatile memory intrinsic lowering has visible FIXME notes: volatile memcpy/memmove/memset-to-libcall may not fully preserve volatile semantics.
- Always-inline memory intrinsic lowering can emit very large load/store sequences.
- Overlapping unaligned memory-op lowering relies on target hooks and explicit misalignment checks.
- DAG mutation APIs can recursively delete or merge nodes; comments warn they are unsuitable for some combiner/legalizer worklist contexts.
- Debug info transfer/salvage is fragile around fragments, variadic expressions, indirect values, and node deletion.
- Vector handling distinguishes fixed vs scalable vectors throughout; assuming fixed lane counts where scalable vectors are possible would be unsafe.

Study notes:
- The common construction pattern is: assert invariants, canonicalize/fold, build `FoldingSetNodeID`, reuse existing node if present, otherwise allocate, `createOperands`, insert into `CSEMap`, then `InsertNode`.
- `SDNodeFlags` are intersected when an existing node is reused, preventing CSE from over-preserving optimistic flags.
- Memory node identity includes memory VT, synthetic subclass data, address space, and MMO flags; reused memory nodes refine alignment/ranges.
- Pointer arithmetic uses `PTRADD` only when target policy requires preserving pointer arithmetic; otherwise it emits integer `ADD` with `InBounds` cleared.
- The memory intrinsic path tries, in order: small inline load/store expansion, target-specific lowering, forced inline expansion when required, then libcall lowering.

### Chunk 3: `chunk-d80948323e7e-00003-of-00003`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/SelectionDAG.cpp`

This chunk implements utility behavior for LLVM SelectionDAG nodes and values, especially DAG graph queries, vector reduction recognition, vector legalization helpers, constant vector analysis, chain reasoning, alignment inference, operand creation, token factor construction, identity constants, libcall emission, debug/extra-info propagation, and cycle checking.

Important symbols and behavior:

- `SDNode::isOnlyUserOf`, `SDNode::areOnlyUsersOf`, `SDValue::isOperandOf`, `SDNode::isOperandOf` provide graph-use and operand membership queries over DAG users/operands.
- `SDValue::reachesChainWithoutSideEffects` performs a bounded chain walk through `TokenFactor` nodes and unordered loads to determine whether one chain reaches another without crossing side effects.
- `SelectionDAG::matchBinOpReduction` recognizes vector reduction idioms ending in `EXTRACT_VECTOR_ELT` index zero. It validates candidate binops, FP reassociation/NSZ flags for `FADD`, shuffle masks, partial reductions, and subvector-reduction patterns.
- `SelectionDAG::UnrollVectorOp` and `UnrollVectorOverflowOp` scalarize vector operations by extracting elements, applying scalar DAG ops, and rebuilding vectors. They include special handling for multi-result ops, `VSELECT`, shifts/rotates, `SIGN_EXTEND_INREG`, `ADDRSPACECAST`, and overflow-result boolean vectors.
- `areNonVolatileConsecutiveLoads` checks whether two simple, non-volatile, non-indexed loads with the same chain and memory width are consecutive using `BaseIndexOffset`.
- `InferPtrAlign` derives pointer alignment from global-address-plus-offset or frame-index-plus-offset forms.
- `SplitScalar`, `GetSplitDestVTs`, `GetDependentSplitDestVTs`, `SplitVector`, `SplitEVL`, `WidenVector`, and `ExtractVectorElements` support type legalization and vector splitting/widening.
- `BuildVectorSDNode` helpers analyze constant build vectors: splats, repeated sequences, raw bit recasting across element sizes/endian modes, FP power-of-two splats, arithmetic sequences, and constant-only checks.
- `ShuffleVectorSDNode::isSplatMask` classifies shuffle masks as splats when all defined mask lanes select the same source lane.
- `SelectionDAG::isConstantIntBuildVectorOrConstantInt`, `isConstantFPBuildVectorOrConstantFP`, and `isBoolConstant` classify constants, splats, and target boolean encodings.
- `SelectionDAG::createOperands` allocates `SDUse` operands, wires users, propagates divergence from operands, asks `TargetLowering` about uniform/source-of-divergence nodes, and checks for cycles.
- `getTokenFactor` chunks operand lists to respect `SDNode::getMaxNumOperands`.
- `getIdentityElement` returns neutral constants for integer, floating, min/max, and reduction-like opcodes using fast-math flags where relevant.
- `getPartialReduceMLS` rewrites subtract-style partial multiply-accumulate reductions by negating operands or accumulators.
- `makeStateFunctionCall` builds a libc/libcall DAG call for one-pointer-argument floating-point state functions and returns the outgoing chain.
- `copyExtraInfo` propagates `NodeExtraInfo` from replaced nodes to new DAG nodes, with special deep-copy behavior for `PCSections`.
- `checkForCycles` is debug-only cycle detection over operand edges, optionally forced or enabled under `EXPENSIVE_CHECKS`.

Key dependencies visible in the chunk include SelectionDAG core types (`SDNode`, `SDValue`, `EVT`, `SDLoc`, `SDUse`), target hooks (`TargetLowering`, `TargetLibraryInfo`-style libcall access through `Libcalls`), LLVM ADTs (`SmallVector`, `SmallPtrSet`, `DenseSet`, `ArrayRef`, `BitVector`, `APInt`, `APFloat`, `MaybeAlign`), machine frame information, and ISD opcode conventions.

Integration role: this code sits in the central DAG construction/legalization utility layer. Many later combines, legalizers, and target lowerings depend on these helpers to recognize canonical DAG patterns, preserve chains and side-effect ordering, scalarize unsupported vector operations, classify constants, propagate metadata-like node info, and maintain DAG invariants.

Risks and sharp edges:

- `reachesChainWithoutSideEffects` is intentionally shallow; callers must not treat failure as proof of side effects.
- Reduction matching depends on exact shuffle-mask shapes and FP flags; missing flags can intentionally block transformations.
- Vector unrolling assumes operand/result vector shapes line up; special opcode cases are required where scalar forms differ from vector forms.
- `BuildVectorSDNode::isConstantSplat` notes limitations for element widths below 8 bits and non-power-of-two-style splat discovery.
- `isArithmeticSequence` uses modular arithmetic and only tries one stride candidate after factoring powers of two.
- `copyExtraInfo` has bounded recursive reachability and a best-effort fallback in non-assert builds if the graph is unexpectedly deep.
- Cycle checks are compiled out in release builds unless assertions/expensive checks are active.

Study notes: read this chunk as infrastructure rather than one feature. The main themes are DAG canonical-form recognition, legality-driven vector decomposition, target-sensitive constant interpretation, and preserving correctness metadata while nodes are replaced. Pay close attention to where target hooks (`TLI`) and flags (`SDNodeFlags`, boolean contents, fast-math flags) gate transformations; those are the ABI/codegen correctness boundaries.
