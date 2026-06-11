# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/StatepointLowering.cpp

Source group: `group-006311-050de08dfb0e`
Grouped report: `Docs/researches/groups/group-006311-050de08dfb0e_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/StatepointLowering.cpp`
- Purpose: lowers GC `statepoint` / `gc.result` / `gc.relocate` and deopt bundles into SelectionDAG plus `TargetOpcode::STATEPOINT`, with stackmap metadata and relocation bookkeeping.
- Important symbols/config:
  - stats/options: `NumSlotsAllocatedForStatepoints`, `NumOfStatepoints`, `StatepointMaxSlotsRequired`, `UseRegistersForDeoptValues`, `UseRegistersForGCPointersInLandingPad`, `MaxRegistersForGCPointers`.
  - allocation/reuse helpers: `allocateStackSlot`, `findPreviousSpillSlot`, `reservePreviousStackSlotForValue`, `spillIncomingStatepointValue`.
  - core lowering path: `lowerStatepointMetaArgs`, `LowerAsSTATEPOINT`, `LowerStatepoint`, `LowerCallSiteWithDeoptBundleImpl`.
  - relocate/result consumers: `visitGCResult`, `visitGCRelocate`, `LowerDeoptimizeCall`, `LowerDeoptimizingReturn`.
- Dependencies and integration:
  - Works inside `SelectionDAGBuilder`, using `FunctionLoweringInfo::StatepointRelocationMaps`, `MachineFrameInfo`, stackmap encodings, calling-convention lowering, and GC strategy metadata.
  - Reuses normal call lowering by lowering a temporary call, then reverse-engineering the resulting `CALLSEQ_*`/call node shape to replace it with a `STATEPOINT`.
- Key behavior:
  - Chooses per-value lowering strategy for deopt and GC args: direct constant/frame-index encoding, explicit spill slot, or vreg result tied to the statepoint.
  - Reuses dedicated statepoint spill slots across safepoints when profitable, with a bounded recursive lookup through relocates, bitcasts, and PHIs.
  - Emits extra `GC_TRANSITION_START/END` nodes when requested by statepoint flags.
  - Records relocation results as one of `SDValueNode`, `VReg`, `Spill`, or `NoRelocate`, then later `visitGCRelocate` reproduces the chosen form.
  - Handles cross-block `gc.result` and `gc.relocate` by exporting/copying through virtual registers when necessary.
- Risks:
  - The implementation depends on the exact DAG shape produced by normal call lowering; target or call-lowering changes can break the reverse-engineering assumptions.
  - `isGCValue` is conservative by default, so misclassification can force extra spills or metadata.
  - Spill-slot reuse heuristics are intentionally shallow (`LookUpDepth = 6`) and incomplete for PHI/update cases.
  - Register-based lowering is gated by options and landing-pad restrictions; cross-block/local cases split across several code paths.
- Study notes:
  - Best reading order: `LowerStatepoint` -> `LowerAsSTATEPOINT` -> `lowerStatepointMetaArgs` -> `lowerIncomingStatepointValue` -> `visitGCRelocate`.
  - Pay attention to operand layout comments; stackmap/statepoint consumers depend on that serialized order exactly.
  - The memref list attached to `STATEPOINT` is ABI/tooling relevant because it describes stack slots and explicit alloca references.
