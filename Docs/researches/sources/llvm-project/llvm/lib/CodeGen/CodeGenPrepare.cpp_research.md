# Research: sources/llvm-project/llvm/lib/CodeGen/CodeGenPrepare.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/CodeGen/CodeGenPrepare.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/CodeGenPrepare.cpp/chunk-10ded89a6818-00001-of-00002_research.md` |
| 2 | 262144-363581 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/CodeGen/CodeGenPrepare.cpp/chunk-10ded89a6818-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-10ded89a6818-00001-of-00002`

## `sources/llvm-project/llvm/lib/CodeGen/CodeGenPrepare.cpp`

This chunk implements the front half of LLVM’s `CodeGenPrepare` function pass, which rewrites LLVM IR into forms that are easier or cheaper for SelectionDAG-based code generation. The visible code covers pass setup, main iteration, block cleanup, branch/compare prep, call/intrinsic prep, GC relocate simplification, address-mode sinking, type-promotion transactions, and several target-driven late IR rewrites.

Important symbols and configuration:

- `CodeGenPrepare`: main worker class holding target analyses (`TargetMachine`, `TargetLowering`, `TargetRegisterInfo`, `TargetTransformInfo`, `TargetLibraryInfo`), CFG/profile analyses (`DominatorTree`, `LoopInfo`, `BFI`, `BPI`, `PSI`), and per-function state such as `SunkAddrs`, `InsertedInsts`, `PromotedInsts`, `RemovedInsts`, `LargeOffsetGEPMap`, and `FreshBBs`.
- `CodeGenPrepareLegacyPass` and `CodeGenPreparePass::run`: legacy and new pass-manager entry points. Both initialize the same worker state and call `CodeGenPrepare::_run`.
- Hidden `cl::opt` flags control many transformations, including branch opts, GC opts, select-to-branch, address sinking behavior, extension/load promotion, large GEP offset splitting, PHI type optimization, and huge-function throttling.
- `ModifyDT`: tracks whether a transform changed only local instruction order or the CFG/dominator tree.
- `ExtAddrMode`: LLVM IR-level extension of `TargetLowering::AddrMode`, retaining actual `Value *` fields for base/scaled registers and inbounds state.
- `TypePromotionTransaction`: rollback-capable IR mutation system used while speculatively pushing sign/zero extensions through address expressions.
- `AddressingModeMatcher` and `AddressingModeCombiner`: target-aware machinery for matching, combining, and sinking address computations into memory users.
- `PhiNodeSet` and `SimplificationTracker`: deterministic helper structures for creating/matching PHIs/selects during address-mode combining.

Main flow visible in `_run`:

- Sets section prefixes (`hot`, `unlikely`, `unknown`) using basic-block-sections profile and profile-summary information.
- Optionally performs slow-division bypassing.
- Removes `llvm.assume` before block cleanup.
- Eliminates mostly-empty PHI-only branch blocks, then optionally splits branch conditions and indirect-branch critical edges.
- Iterates over blocks calling `optimizeBlock` until no more changes. For huge functions, uses `FreshBBs` to avoid repeatedly scanning every block.
- Performs deferred cleanup/combining after each iteration: `mergeSExts`, `splitLargeGEPOffsets`, `optimizePhiTypes`, `eliminateFallThrough`, and deletion of removed promoted instructions.
- After the main loop, folds terminators, deletes dead blocks, simplifies GC relocates, and repairs debug/pseudo-probe placement.

Important implemented transformations in this chunk:

- Block cleanup:
  - `eliminateAssumptions`
  - `eliminateFallThrough`
  - `eliminateMostlyEmptyBlocks`
  - `eliminateMostlyEmptyBlock`
  - profitability checks to avoid removing useful loop preheaders or switch/indirect-branch copy-placement blocks.
- GC:
  - `simplifyOffsetableRelocate` replaces derived `gc.relocate` calls with GEPs from a relocated base when offsets are small constant GEP indices and placement is safe.
- Cast/compare sinking:
  - `SinkCast` and `OptimizeNoopCopyExpression`
  - `sinkCmpExpression`
  - `foldICmpWithDominatingICmp`
  - `swapICmpOperandsToExposeCSEOpportunities`
  - `foldFCmpToFPClassTest`
- Arithmetic compare folding:
  - unsigned add/sub overflow compares can be rewritten to `llvm.uadd.with.overflow` / `llvm.usub.with.overflow`.
  - `unfoldPowerOf2Test` decanonicalizes `ctpop`-based power-of-two tests when target `ctpop` is not cheap.
  - `optimizeURem` can replace `urem` of a loop increment with a secondary remainder induction value under strict loop/NUW/invariance conditions.
- Calls/intrinsics:
  - pointer argument alignment improvements via target lowering hooks.
  - memcpy/memmove/memset alignment refinement.
  - cold-call address sinking.
  - deletion or folding of runtime-check/widenable-condition intrinsics.
  - AArch64 `stxr`/`stlxr` zext sinking.
  - invariant-group intrinsic stripping.
  - `cttz`/`ctlz` despeculation when zero input is defined and counting zeros is expensive.
  - masked gather/scatter/load/store address canonicalization.
  - mul-with-overflow splitting into fast no-overflow and fallback overflow paths.
- Tail calls:
  - `dupRetToEnableTailCallOpts` duplicates return instructions into predecessor blocks when doing so enables likely tail calls, handling PHIs, bitcasts, extractvalue, pseudo probes, lifetime ends, and `fake_use`.

Dependencies and integration role:

- Heavily depends on LLVM IR, analysis, transform-utils, CodeGen target interfaces, and SelectionDAG concepts.
- Target-specific profitability and legality come mostly from `TargetLowering`, `TargetRegisterInfo`, `TargetTransformInfo`, and `TargetMachine`.
- CFG updates are coordinated through `DomTreeUpdater`; `LoopInfo`, `BFI`, and `BPI` are updated or rebuilt in selected paths.
- This pass sits late enough to make target-informed IR changes, but before instruction selection, so it intentionally shapes IR for SelectionDAG’s block-local matching limitations.

Risks and sharp edges visible here:

- Many transforms are heuristic and target-dependent; profitability mistakes can increase register pressure or code size.
- CFG rewrites must keep `DominatorTree`, `LoopInfo`, `BFI`, and PHIs consistent. The code includes explicit update paths and debug verification hooks.
- Address sinking is complex around PHIs/selects, non-integral pointers, address spaces, TLS globals, and pointer/int casts.
- Type promotion is speculative and relies on precise rollback; missed rollback state could corrupt IR.
- Huge-function handling intentionally trades optimization coverage for compile-time control.
- Several comments note incomplete or conservative behavior, especially around GC relocate dominance, GEP splitting, gather/scatter forms, and overflow optimization refinements.

Study notes:

- Start with `_run` to understand pass sequencing and why some cleanups happen before/after the main optimization loop.
- Then study `optimizeCallInst`, `optimizeCmp`, and `optimizeMemoryInst`; these are major dispatch points for target-aware rewrites.
- `AddressingModeMatcher` is central to CodeGenPrepare’s purpose: it reconstructs legal target address modes from IR and decides whether to sink or duplicate computations.
- `TypePromotionTransaction` is worth reading as infrastructure before studying extension-load promotion, because much of the promotion logic assumes rollback semantics.
- The file is intentionally conservative in many places because it runs very late, where IR changes directly affect register pressure, tail calls, debug info, and SelectionDAG pattern visibility.

### Chunk 2: `chunk-10ded89a6818-00002-of-00002`

## `sources/llvm-project/llvm/lib/CodeGen/CodeGenPrepare.cpp`

**Purpose:** This chunk contains late IR-to-codegen preparation transforms: reshaping GEPs, PHIs, extensions, selects, vector/scalar transitions, switches, stores, branches, debug records, and pseudo probes so later instruction selection can produce better target code.

**Important symbols/configuration:**
- `CodeGenPrepare::splitLargeGEPOffsets()` rewrites large-offset GEP groups by creating new pointer bases with `CreatePtrAdd`, using `TargetLowering::getPreferredLargeGEPBaseOffset()` and `isLegalAddressingMode()`.
- `optimizePhiType()` / `optimizePhiTypes()` convert connected PHI/load/store/bitcast islands to a target-preferred type via `TLI->shouldConvertPhiType()`.
- `optimizeExt()`, `performAddressTypePromotion()`, `optimizeExtUses()`, and `optimizeLoadExt()` promote/sink extensions, form ext-loads, and insert masks after loads when target lowering can fold them.
- `optimizeSelectInst()` expands profitable scalar `select` sequences into branches/PHIs, freezes the condition, optionally sinks expensive operands, and updates CFG analyses.
- `optimizeShiftInst()` and `optimizeFunnelShift()` turn vector shift-by-select into select-of-shifts when scalar vector shifts are cheaper.
- `optimizeShuffleVectorInst()` rewrites splat shuffles to target-preferred scalar element types.
- `VectorPromoteHelper` supports pushing `extractelement` down through scalar arithmetic so `store(extractelement)` can combine.
- `splitMergedValStore()` splits merged integer stores into narrower stores when target lowering says multiple stores are cheaper.
- `tryUnmergingGEPsAcrossIndirectBr()` rewrites related GEP chains across `indirectbr` edges to reduce live values/register pressure.
- `optimizeBranch()` rewrites some compares against constants into compares against zero when the target prefers that form.
- `optimizeInst()` is the central per-instruction dispatcher for the visible transforms.
- `optimizeBlock()` repeatedly scans a block, handles bitreverse idiom recognition, and may duplicate returns for tail-call optimization.
- `placeDbgValues()` and `fixupDbgVariableRecord()` repair debug locations after sinking/moving values.
- `splitBranchCondition()` splits `and`/`or` branch conditions into multiple conditional branches for cheap-jump targets.

**Dependencies:** Heavy use of LLVM IR APIs (`Instruction`, `PHINode`, `LoadInst`, `StoreInst`, `GetElementPtrInst`, `SwitchInst`, `SelectInst`, `DbgVariableRecord`), analysis/target interfaces (`TargetLowering`, `TargetTransformInfo`, `DataLayout`, `DominatorTree`, `DomTreeUpdater`, `LoopInfo`, `BlockFrequencyInfo`, `ProfileSummaryInfo`), pattern matching helpers (`match`, `m_*`), and utility containers (`SmallVector`, `SmallPtrSet`, `DenseMap`, `SetVector`). CFG edits depend on helpers such as `SplitBlockAndInsertIfThenElse`, `SplitEdge`, and PHI repair utilities.

**Integration role:** This is the target-aware cleanup and profitability layer before instruction selection. It deliberately reverses or reshapes canonical IR when the backend prefers a different form, such as address-mode-friendly GEPs, extloads, branchable selects, split stores, zero compares, or store/extract combinations. `optimizeInst()` plugs these transforms into the block walk, while `FreshBBs`, `InsertedInsts`, `RemovedInsts`, and `CurInstIterator` coordinate reprocessing and avoid transform interference.

**Risks:**
- Many transforms alter CFG or dominance-sensitive uses; correctness depends on precise updates to `DTU`, `LI`, PHIs, debug records, and current iterators.
- Poison/UB handling is subtle: select-to-branch freezes conditions; promoted arithmetic avoids dangerous RHS division/rem; shifted/truncated users drop NSW where needed; GEP nowrap flags are intersected after unmerging.
- Address and type transforms rely on target hooks. Incorrect target legality/profitability answers can produce worse code or invalid lowering assumptions.
- Large-offset GEP splitting uses signed constants with implicit truncation, explicitly marked with a TODO referencing possible truncation concerns.
- Scalable vectors are intentionally rejected in some store-splitting paths; extending those transforms needs extra care.
- In `splitBranchCondition()`, scaled branch weights are computed into `NewTrueWeight`/`NewFalseWeight`, but the visible metadata calls pass the original weights; this should be verified in the full file/history.

**Study notes:** Read this chunk as a collection of late, target-specific IR shape repairs rather than generic simplifications. The key recurring pattern is: identify an IR idiom, query `TLI`/`TTI` for target desirability, rewrite locally, then preserve analysis/debug/iterator state. Pay special attention to safeguards around one-use checks, same-block restrictions, legality hooks, metadata copying, PHI updates, and poison-preserving rewrites.
