# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/DAGCombiner.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/DAGCombiner.cpp`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/DAGCombiner.cpp/chunk-9e096a2aebd5-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/DAGCombiner.cpp/chunk-9e096a2aebd5-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/DAGCombiner.cpp/chunk-9e096a2aebd5-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/DAGCombiner.cpp/chunk-9e096a2aebd5-00004-of-00005_research.md` |
| 5 | 1048576-1255027 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/DAGCombiner.cpp/chunk-9e096a2aebd5-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-9e096a2aebd5-00001-of-00005`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/DAGCombiner.cpp`

This chunk implements the front half of LLVM’s SelectionDAG combiner: a codegen optimization pass that rewrites `SDNode`s into fewer, simpler, or more target-friendly DAG nodes before and after legalization. It is explicitly not IR `instcombine`; it works on lowering artifacts such as chains, loads/stores, target legality, carry nodes, vector reductions, and addressing-mode-sensitive patterns.

Important symbols and configuration:

- `DAGCombiner`: central class owning the combine loop, worklist, pruning list, alias-analysis handle, legality phase flags, and target hooks.
- `Run(CombineLevel AtLevel)`: initializes legality state, fills the worklist, legalizes nodes if needed, calls `combine()`, replaces uses, and deletes dead nodes.
- `visit(SDNode *)`: opcode dispatcher for many `ISD::*` node kinds.
- `combine(SDNode *)`: tries generic combines, target-specific `TLI.PerformDAGCombine`, promotion combines, and commuted CSE.
- Worklist helpers: `AddToWorklist`, `removeFromWorklist`, `getNextWorklistEntry`, `deleteAndRecombine`, `recursivelyDeleteUnusedNodes`.
- Replacement helpers: `CombineTo`, `CommitTargetLoweringOpt`, `ReplaceLoadWithPromotedLoad`.
- Hidden command-line controls include alias analysis, TBAA, load slicing stress, store merging, token-factor inline limits, load/op/store narrowing, topological sorting, and full combiner disablement.
- Statistics track nodes combined, indexed-load/store creation, load/store narrowing, sliced loads, FP-load/store-to-int transforms, and FP logic conversions.

Dependencies are deep in LLVM CodeGen and Analysis: `SelectionDAG`, `SelectionDAGNodes`, `TargetLowering`, `SelectionDAGTargetInfo`, `MachineFunction`, `MachineMemOperand`, `AliasAnalysis`, `BatchAAResults`, `KnownBits`, `SDPatternMatch`, and target/library/query APIs. The chunk also includes local headers `MatchContext.h` and `SDNodeDbgValue.h`, with visible template use of `EmptyMatchContext` and `VPMatchContext`.

The integration role is central to SelectionDAG lowering. The combiner runs at multiple `CombineLevel`s and changes behavior based on `LegalTypes`, `LegalOperations`, and `LegalDAG`. It coordinates generic canonicalization with target hooks through `TargetLowering::DAGCombinerInfo`, allowing targets to add worklist entries, replace nodes, delete unused nodes, and commit target-lowering optimizations.

Visible combine families include:

- Chain simplification: `visitTokenFactor`, chain operand pruning, token-factor flattening under `TokenFactorInlineLimit`.
- Multi-result cleanup: `visitMERGE_VALUES`, `SimplifyNodeWithTwoResults`, `*_LOHI`, `*ADDO*`, `*SUBO*`.
- Integer arithmetic: add/sub reassociation, average idiom formation, saturating add/sub, carry/borrow diamond reconstruction, division/remainder strength reduction, multiply-by-constant decomposition.
- Pointer arithmetic: `visitPTRADD` preserves/creates addressing-mode opportunities and respects target permission for potentially out-of-bounds pointer-arithmetic transforms.
- Vector handling: vector binop simplification, step/vector-scale folding, vector reductions reassociation, build-vector constant recognition.
- Logic/setcc folding: setcc equivalence helpers, folding logic of comparisons, bitwise-op hoisting through casts/shifts/shuffles.
- Demand-driven simplification: `SimplifyDemandedBits` and `SimplifyDemandedVectorElts` delegate to `TargetLowering`.

Key risks and invariants:

- Worklist correctness is delicate: deleted nodes are represented as null entries, `CombinerWorklistIndex` uses sentinel values, and listeners remove/track nodes during mutation.
- Combines must preserve legality by phase. Many transforms are guarded by `LegalOperations`, `LegalTypes`, `hasOperation`, and target-specific legality checks.
- Addressing-mode combines are conservative. `reassociationCanBreakAddressingModePattern` prevents reassociation from undoing useful CodeGenPrepare splits or target-legal memory offsets.
- Poison/undef/freeze semantics matter. Several transforms explicitly freeze operands, avoid opaque constants, preserve/dismiss flags, or handle exact division carefully.
- Multi-result nodes require `CombineTo` discipline so result counts/types match and dead values are handled safely.
- Compile-time controls are present: token-factor inlining and store-merge dependence limits prevent pathological quadratic/exponential behavior.

Study notes:

- Start with `Run()`, `combine()`, and `visit()` to understand the lifecycle.
- Then study `CombineTo()` and `recursivelyDeleteUnusedNodes()` because most correctness depends on replacement/deletion mechanics.
- Arithmetic visitors are pattern-heavy; read them with `SDPatternMatch` helpers in mind.
- Target interaction is pervasive: most profitable/legal decisions are delegated to `TargetLowering`.
- This chunk ends mid-file during FP min/max helper code, so later floating-point, memory, vector, and load/store implementations are not visible here.

### Chunk 2: `chunk-9e096a2aebd5-00002-of-00005`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/DAGCombiner.cpp`

This chunk is a dense part of LLVM SelectionDAG combining. It implements target-aware canonicalization and strength reduction for compares, boolean logic, bit operations, shifts, rotates/funnel shifts, byte swaps, load/store merging, absolute difference, select lowering, and masked memory operations.

Important symbols and roles:

- `foldAndOrOfSETCC()` folds `and/or` of comparisons into min/max compares, ABS-based compares, or compact bit-test style expressions when target hooks allow it.
- `visitAND()`, `visitOR()`, `visitXOR()` are the main bitwise combine visitors. They handle constants, vectors, reassociation, reductions, demanded bits, masked merge patterns, carry diamonds, byte-swap idioms, rotate idioms, and target-specific profitability checks.
- `visitSHL()`, `visitSRA()`, `visitSRL()`, `visitRotate()`, `visitFunnelShift()` combine shift/rotate forms, including exact-shift cancellation, shift-pair masking, rotate/funnel recognition, CTZ/CTLZ-related transforms, multiply-high recognition, and average idioms.
- `MatchRotate()` and helpers such as `extractShiftForRotate()`, `matchRotateSub()`, `MatchRotatePosNeg()`, and `MatchFunnelPosNeg()` recognize rotate/funnel-shift idioms from `shl/srl/or/add` patterns.
- `MatchBSwapHWordLow()`, `MatchBSwapHWord()`, `isBSwapHWordElement()`, and related helpers recognize halfword byte-swap patterns and rewrite them to `BSWAP`, `ROTL`, `ROTR`, or shift/or fallbacks.
- `calculateByteProvider()`, `MatchLoadCombine()`, and `mergeTruncStores()` reconstruct multi-byte scalar values from narrow loads/stores and combine them into wider memory operations, optionally with `BSWAP` or rotate.
- `isAndLoadExtLoad()`, `isLegalNarrowLdSt()`, `SearchForAndLoads()`, and `BackwardsPropagateMask()` push masks toward loads so loads can be narrowed or converted to zero-extending loads.
- `foldABSToABD()`, `visitABS()`, `visitABS_MIN_POISON()`, and `foldSelectToABD()` convert absolute-difference idioms to `ABDS`/`ABDU`.
- `foldSelectOfConstants()`, `foldBoolSelectToLogic()`, `foldVSelectToSignBitSplatMask()`, and `visitSELECT()` lower select patterns into arithmetic, logic, min/max, ABD, UMIN, `SELECT_CC`, or boolean masks.
- `visitVPSCATTER()`, `visitMSCATTER()`, and visible start of `visitMSTORE()` simplify masked/VP memory ops, including zero-mask elimination and refinement of gather/scatter base/index forms.

Key dependencies visible in the chunk:

- SelectionDAG APIs: `DAG.getNode`, `getSetCC`, `getLoad`, `getExtLoad`, `getStore`, `getMaskedGather`, `getMaskedScatter`, `getScatterVP`, `FoldConstantArithmetic`, `MaskedValueIsZero`, `computeKnownBits`, `ComputeNumSignBits`, worklist and replacement helpers.
- Target hooks from `TargetLowering`: legality/profitability checks for operations, load/store legality, boolean contents, rotate/funnel support, `hasAndNot`, bit-test support, shuffle legality, memory access allowance, and indexed gather/scatter cleanup.
- Core LLVM types and utilities: `SDValue`, `SDNode`, `EVT`, `MVT`, `APInt`, `KnownBits`, `SDNodeFlags`, `LoadSDNode`, `StoreSDNode`, `MaskedLoadSDNode`, `MaskedGatherSDNode`, `MaskedScatterSDNode`, `VPScatterSDNode`, `BaseIndexOffset`.
- Pattern helpers: `sd_match`, `m_And`, `m_Or`, `m_Xor`, `m_Shl`, `m_Srl`, `m_Sra`, `m_SetCC`, `m_OneUse`, constants/splats, `isBitwiseNot`, and opcode predicates.

Integration role:

This code sits in the SelectionDAG optimization pipeline and rewrites DAG nodes before or after legalization depending on `LegalOperations`, `LegalTypes`, and target hooks. Many transforms are intentionally conditional on legality/profitability so the same generic combine logic can serve many backends without forcing unsupported operations. It also interacts with DAG memory ordering when replacing several loads/stores with a single wider operation.

Risks and correctness constraints:

- Floating-point min/max folding is guarded by NaN and signaling-NaN reasoning; `FMINNUM`, `FMAXNUM`, and IEEE variants are not interchangeable without flags or proof.
- Many folds require `hasOneUse()` to avoid increasing instruction count or changing shared subexpressions.
- Load/store combines reject volatile, atomic, indexed, unsupported, non-round, or unsafe-width memory accesses.
- Endianness is explicitly modeled in load/store and byte-swap combines; some vector/funnel load folds are little-endian only in this chunk.
- Shift transforms carefully guard against overshifts, poison-sensitive cases, exact flags, no-wrap flags, and differing shift amount types.
- Select-to-math transforms depend on boolean representation and are often restricted before legalization to avoid conflicting with backend lowering preferences.

Study notes:

Focus first on `visitAND`, `visitOR`, `visitXOR`, and the shift visitors because they are the main dispatch points. Then trace helper families by pattern class: compare folding, rotate/bswap recognition, memory-width combining, and select lowering. Most combines follow the same structure: prove a semantic identity, check one-use/profitability, ask `TargetLowering` about legality, build replacement DAG nodes, and preserve or intentionally set flags.

### Chunk 3: `chunk-9e096a2aebd5-00003-of-00005`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/DAGCombiner.cpp`

This chunk implements many `DAGCombiner` visit/fold routines for SelectionDAG optimization, mainly around vector memory ops, selects/comparisons, integer extension/truncation/load narrowing, bitcasts, freeze semantics, and floating-point arithmetic combines. Its role is late-middle codegen canonicalization: rewrite DAG nodes into cheaper, more legal, or more target-preferred forms before/during/after legalization.

Important visible symbols include `visitMLOAD`, `visitMGATHER`, `visitVSELECT`, `visitSETCC`, `visitSIGN_EXTEND`, `visitZERO_EXTEND`, `visitANY_EXTEND`, `visitTRUNCATE`, `visitBITCAST`, `visitFREEZE`, and FP visitors such as `visitFADD`, `visitFSUB`, `visitFMUL`, `visitFDIV`, `visitFREM`, `visitFSQRT`, `visitFMA`, and `visitFCOPYSIGN`. Helper folds include `foldPartialReduceMLAMulOp`, `foldPartialReduceAdd`, `tryToFoldExtOfLoad`, `tryToFoldExtOfMaskedLoad`, `tryToFoldExtOfAtomicLoad`, `reduceLoadWidth`, `CombineExtLoad`, `CombineZExtLogicopShiftLoad`, `matchVSelectOpSizesWithSetCC`, `foldBitcastedFPLogic`, `combineRepeatedFPDivisors`, and `combineFMulOrFDivWithIntPow2`.

Dependencies are heavily SelectionDAG-internal: `SelectionDAG`, `TargetLowering`, `EVT/MVT`, `SDValue/SDNode`, `LoadSDNode`, `MaskedLoadSDNode`, `MaskedGatherSDNode`, `VP*SDNode`, `MachineMemOperand`, `APInt/APFloat`, known-bits and known-FP-class analysis, SD pattern matchers, target legality/profitability hooks, fast-math flags, memory operands, AA info, debug values, and data-layout endianness.

Major transformations visible here include:
- masked/vector memory simplifications: zero masks become passthrough/chain, all-ones masks become unmasked loads/stores, unit-stride VP strided loads/stores become regular VP ops, and gather/histogram addressing is refined;
- vector select rewrites: constant selects to arithmetic, all-ones/zeros select masks to bitwise logic, abs/min/max/saturating-add/sub patterns, and concat/select reshaping;
- extension/load combines: `sext/zext/aext(load)` into extending loads, masked/atomic variants, extload widening, vector extload splitting, preserving or salvaging debug info where loads are replaced;
- truncation/load narrowing: `reduceLoadWidth` rewrites trunc/shift/mask/sign-extend-inreg users into narrower or extending loads, with explicit volatile/atomic legality checks and endian pointer adjustment;
- bitcast combines: constant vector folding, bitcasted loads, FP sign-bit logic to `fabs/fneg/copysign` forms, consecutive load merging through `BUILD_PAIR`, and shuffle bitcast cleanup;
- FP arithmetic combines: constant folding, reassociation under flags, FADD/FSUB/FMUL to FMA/FMAD, reciprocal/divisor sharing, sqrt/rsqrt estimates, divide/multiply by integer powers of two through exponent manipulation, and selected strict FP fadd-to-fsub rewrites.

Integration-wise, every combine is gated by phase state (`LegalTypes`, `LegalOperations`, `LegalDAG`, `Level`), target hooks (`isOperationLegalOrCustom`, `isLoadLegal`, `isVectorLoadExtDesirable`, `isFMAFasterThanFMulAndFAdd`, etc.), and semantic flags (`nsw/nuw`, nonneg, fast-math flags, `undef`/`poison` handling). Rewrites use `DAG.getNode`, `DAG.getLoad`, `DAG.getExtLoad`, `CombineTo`, `ReplaceAllUsesOfValueWith`, `AddToWorklist`, and sometimes manual deletion of unused nodes.

Risks are mostly semantic preservation risks. Memory rewrites must preserve chain ordering, volatility/atomic constraints, address spaces, alias info, ranges metadata, alignment, endianness, and extension type. FP rewrites depend on fast-math flags and denormal/NaN/Inf behavior; several comments explicitly limit transforms to `nnan`, `ninf`, `nsz`, `reassoc`, `contract`, or `allowReciprocal`. `freeze` combines are delicate because replacing all uses can create cycles temporarily and must avoid changing poison/undef semantics. Debug-info salvage around extending loads is easy to regress if new load-folding paths do not transfer or repair `DBG_VALUE`s.

Study notes: this chunk is a good map of SelectionDAG combine style. Most folds follow the pattern: match narrow shape, check use counts and target legality/profitability, preserve semantic flags/metadata, build replacement DAG nodes, then update worklists/chains. The code repeatedly avoids profitable-looking transforms when legalization phase or target hooks suggest they may create illegal DAGs. For compiler study, focus on `tryToFoldExtOfLoad` and `reduceLoadWidth`: they show how apparently simple algebraic combines become ABI- and memory-model-sensitive in instruction selection.

### Chunk 4: `chunk-9e096a2aebd5-00004-of-00005`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/DAGCombiner.cpp`

This chunk implements many `DAGCombiner` rewrites for LLVM SelectionDAG nodes after IR has been lowered into target-aware DAG form. The visible code is optimization-heavy: it folds constants, removes redundant conversions, rewrites FP/math/vector patterns, and performs load/store forwarding, narrowing, slicing, indexing, and merging when target legality and profitability checks allow it.

Important symbols and behaviors:

- Floating-point conversion combines:
  - `foldFPToIntToFP` rewrites `fpto[us]i -> [us]itofp` into `FTRUNC`, optionally preserving clamp semantics with `fmin/fmax`-style nodes.
  - `visitSINT_TO_FP`, `visitUINT_TO_FP`, `visitFP_TO_SINT`, `visitFP_TO_UINT`, `visitFP_ROUND`, `visitFP_EXTEND`, `visitFTRUNC`, `visitFNEG`, `visitFABS`, and `visitFMinMax` handle constants, undef/poison behavior, signed-zero sensitivity, fast-math flags, and target legality.
  - `eliminateFPCastPair` removes widening-after-narrowing FP cast pairs only with `nnan`, `ninf`, and `allowContract`.

- Branch and condition combines:
  - `visitBRCOND` removes redundant `FREEZE`, converts `BRCOND(SETCC)` into `BR_CC` when legal, and invokes `rebuildSetCC`.
  - `rebuildSetCC` recognizes bit-test-like `and/srl` patterns and `xor` conditions that can become `SETCC`.
  - `visitBR_CC` simplifies compare operands through `SimplifySetCC`.

- Indexed load/store transforms:
  - `getCombineLoadStoreParts`, `CombineToPreIndexedLoadStore`, `shouldCombineToPostInc`, `getPostIndexedLoadStoreOp`, and `CombineToPostIndexedLoadStore` convert eligible loads/stores into pre/post-indexed forms.
  - These depend heavily on `TargetLowering` hooks such as `getPreIndexedAddressParts`, `getPostIndexedAddressParts`, and indexed load/store legality.
  - Cycle avoidance uses predecessor searches with bounded worklists.

- Load forwarding and slicing:
  - `ForwardStoreValueToDirectLoad` forwards a uniquely feeding store into a following load when memory type, offset, endian, scalable-vector, legality, and extension/truncation constraints permit.
  - `SliceUpLoad` rewrites one wide integer load used by `trunc` or `trunc(lshr)` chains into smaller loads if legal and profitable.
  - `LoadedSlice` models slice offsets, used bits, load type, alignment, legality, cost, and whether slicing can avoid expensive register-bank copies.

- Store simplification and merging:
  - `ReduceLoadOpStoreWidth` narrows load-op-store sequences involving `and/or/xor` constants.
  - `TransformFPLoadStorePair` can change a floating-point load/store pair into integer load/store operations when the target prefers it.
  - `mergeConsecutiveStores` and helpers merge consecutive stores of constants, extracted vector elements, or loads.
  - `mergeStoresOfConstantsOrVecElts`, `tryStoreMergeOfConstants`, `tryStoreMergeOfExtracts`, and `tryStoreMergeOfLoads` build wider scalar/vector stores while preserving memory flags, AA metadata, alignment, address space, non-temporal state, and dependency safety.
  - `replaceStoreOfFPConstant` rewrites FP constant stores as integer stores for selected FP types.
  - `replaceStoreOfInsertLoad`, `foldToMaskedStore`, `combineStoreConcatTruncVector`, and `splitMergedValStore` target specific store patterns.

- Vector element and build-vector combines:
  - `visitINSERT_VECTOR_ELT` handles out-of-bounds insert as poison, redundant insert/extract pairs, undef/poison inserts, dynamic insert lowering through stack temporaries, shuffle merging, load combining, and build-vector reconstruction.
  - `visitEXTRACT_VECTOR_ELT` folds extracts from `undef`, `insert_vector_elt`, `scalar_to_vector`, `build_vector`, splats, shuffles, bitcasts, concatenations, and vector loads.
  - `refineExtractVectorEltIntoMultipleNarrowExtractVectorElts` attempts to replace wide element extracts plus trunc/shift users with narrower extracts.
  - `reduceBuildVecExtToExtBuildVec`, `reduceBuildVecTruncToBitCast`, `reduceBuildVecToShuffle`, `convertBuildVecExtToExt`, and `convertBuildVecZextToBuildVecWithZeros` canonicalize `BUILD_VECTOR` forms into shuffles, bitcasts, narrower vectors, or vector extends.

Visible configuration and control points include `LegalOperations`, `LegalTypes`, `Level`, `AfterLegalizeDAG`, `AfterLegalizeTypes`, `AfterLegalizeVectorOps`, `OptLevel`, `ForCodeSize`, `StressLoadSlicing`, `EnableStoreMerging`, `EnableReduceLoadOpStoreWidth`, `EnableShrinkLoadReplaceStoreWithStore`, and `ReduceLoadOpStoreWidthForceNarrowingProfitable`. The code also updates counters such as `PreIndexedNodes`, `PostIndexedNodes`, `NodesCombined`, `SlicedLoads`, `OpsNarrowed`, and `LdStFP2Int`.

Key dependencies are LLVM CodeGen DAG abstractions: `SelectionDAG`, `TargetLowering`, `SDNode`, `SDValue`, `LoadSDNode`, `StoreSDNode`, `MaskedLoadSDNode`, `MaskedStoreSDNode`, `AtomicSDNode`, `BaseIndexOffset`, `MachineMemOperand`, `MachinePointerInfo`, `AAMDNodes`, `EVT`, `MVT`, `APInt`, `APFloat`, `KnownBits`, `TypeSize`, and `Align`. Most transforms are gated by target hooks to avoid creating illegal or unprofitable DAG nodes.

Integration role: this file is a central target-aware canonicalization and peephole optimization layer for SelectionDAG. It sits between generic lowering/legalization phases and target instruction selection, improving DAG shape while respecting target legality, memory ordering, aliasing, endian layout, vector legality, and fast-math constraints.

Risks and tricky areas:

- Many transforms are only correct under specific FP flags (`nsz`, `ninf`, `nnan`, `afn`, `allowContract`) or target options such as `NoSignedZerosFPMath`.
- Memory rewrites must preserve volatile/atomic/simple distinctions, address spaces, AA metadata, non-temporal flags, chain ordering, and dependency acyclicity.
- Big-endian and scalable-vector cases are frequently restricted or explicitly bailed out.
- Several combines are phase-sensitive and avoid running before/after legalization to prevent illegal DAGs or legalization cycles.
- Store merging and indexed addressing rewrites rely on bounded graph searches; missed merges and compile-time safeguards are intentional.

Study notes: read this chunk as a collection of conservative local rewrites, not as one algorithm. The repeated pattern is: match a narrow DAG shape, check one-use/cycle/alias constraints, ask `TargetLowering` whether the replacement is legal or profitable, create replacement nodes, then update chains/worklists carefully. The most important mental model is that SelectionDAG values and chains are separate, so any load/store transform must reason about both data value replacement and memory dependency replacement.

### Chunk 5: `chunk-9e096a2aebd5-00005-of-00005`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/DAGCombiner.cpp`

This chunk is a large mid-to-late portion of LLVM SelectionDAG’s combiner logic. It rewrites DAG nodes into simpler, cheaper, or more target-legal forms before and around legalization. The dominant themes here are vector canonicalization, shuffle/concat/extract/insert simplification, select/setcc folding, reciprocal/sqrt estimate expansion, and memory-chain alias cleanup.

Important symbols and routines:

- `DAGCombiner::visitCONCAT_VECTORS`, `visitEXTRACT_SUBVECTOR`, `visitVECTOR_SHUFFLE`, `visitSCALAR_TO_VECTOR`, `visitINSERT_SUBVECTOR`: core vector combine visitors.
- Helpers such as `combineConcatVectorOfScalars`, `combineConcatVectorOfExtracts`, `combineConcatVectorOfCasts`, `foldExtractSubvectorFromShuffleVector`, `combineShuffleOfScalars`, `combineShuffleToAnyExtendVectorInreg`, `combineShuffleToZeroExtendVectorInReg`, `combineTruncationShuffle`, and `combineShuffleOfBitcast` encode many target-aware vector rewrites.
- `DAGCombiner::SimplifyVBinOp` and `SimplifyVCastOp` scalarize or sink vector operations when splats/shuffles make that cheaper.
- `DAGCombiner::SimplifySelect`, `SimplifySelectOps`, `SimplifySelectCC`, `foldSelectCCToShiftAnd`, `foldSelectOfBinops`, and `convertSelectOfFPConstantsToLoadOffset` implement select/setcc-specific combines.
- `BuildSDIV`, `BuildSDIVPow2`, `BuildUDIV`, `BuildSREMPow2`, `BuildLogBase2`, `BuildDivEstimate`, `buildRsqrtEstimate`, and `buildSqrtEstimate` delegate or construct arithmetic expansions.
- `mayAlias`, `GatherAllAliases`, `FindBetterChain`, `parallelizeChainedStores`, and `findBetterNeighborChains` improve memory dependency chains using alias checks.

The code is heavily dependent on SelectionDAG infrastructure: `SelectionDAG`, `SDNode`, `SDValue`, `EVT`, `ShuffleVectorSDNode`, `BuildVectorSDNode`, `LoadSDNode`, `StoreSDNode`, `MachineMemOperand`, `BaseIndexOffset`, `BatchAAResults`, and `TargetLowering`. Almost every transform is guarded by target queries such as `isTypeLegal`, `isOperationLegalOrCustom`, `isShuffleMaskLegal`, `isExtractSubvectorCheap`, `shouldReduceLoadWidth`, and operation availability checks. It also uses LLVM utility types like `SmallVector`, `APInt`, `ArrayRef`, `SmallSetVector`, `std::optional`, and range helpers.

Integration role: these visitors are invoked by the DAG combiner worklist as it sees specific ISD opcodes. Successful combines create replacement DAG nodes through `DAG.getNode`, `DAG.getVectorShuffle`, `DAG.getBuildVector`, `DAG.getLoad`, etc., and often add new nodes back to the worklist. The file ends with `SelectionDAG::Combine(...)`, which constructs `DAGCombiner` and runs it for the requested `CombineLevel`.

Key risks and invariants:

- Many transforms are legalization-phase sensitive: checks against `LegalTypes`, `LegalOperations`, `LegalDAG`, and `Level` avoid creating illegal nodes or combine/legalize loops.
- Vector rewrites must preserve poison/undef semantics. The code frequently distinguishes `UNDEF` from `POISON`, uses `DAG.getFreeze`, and avoids over-defining lanes.
- Fixed-length and scalable vectors are treated differently. Several combines explicitly reject scalable vectors or rely on `getVectorMinNumElements`.
- Endianness matters for bitcast/truncate/extract/load rewrites; several paths are little-endian only.
- Shuffle combines are constrained by mask legality and operand count; many bails prevent forming unsupported target shuffles.
- Memory-chain optimization is conservative around volatile/atomic operations, scalable sizes, missing memory operands, and alias-analysis uncertainty.

Study notes:

- Read vector combines as pattern rewrites with legality/profitability gates, not purely algebraic simplifications.
- The most important mental model is: SelectionDAG combines can create target-specific “better” forms only when later legalization/lowering can handle them.
- For debugging regressions, inspect whether a combine changes undef/poison behavior, creates an illegal type/op after legalization, or loses target-specific shuffle/load lowering opportunities.
- The memory-chain section is separate in flavor: it tries to expose independent stores/loads by walking chain dependencies and proving non-aliasing.
