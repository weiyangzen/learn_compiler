# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/StatepointLowering.h

Source group: `group-006311-050de08dfb0e`
Grouped report: `Docs/researches/groups/group-006311-050de08dfb0e_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/StatepointLowering.h`
- Purpose: declares `StatepointLoweringState`, the per-builder/per-statepoint bookkeeping object shared by the `.cpp` lowering logic.
- Important symbols/config:
  - lifecycle: `startNewStatepoint`, `clear`.
  - location tracking: `getLocation`, `setLocation`.
  - debug consistency: `scheduleRelocCall`, `relocCallVisited`.
  - spill-slot management: `allocateStackSlot`, `reserveStackSlot`, `isStackSlotAllocated`.
- Dependencies and integration:
  - Stores `DenseMap<SDValue, SDValue>` for current value locations and a `SmallBitVector` aligned with `FunctionLoweringInfo::StatepointStackSlots`.
  - Used by `SelectionDAGBuilder` to remember where incoming or relocated GC values live during a single statepoint sequence.
- Key behavior:
  - Tracks both actual lowering state and debug-only expectations about pending `gc_relocate` visits.
  - Separates persistent function-level spill-slot ownership from per-statepoint “currently allocated” bits.
- Risks:
  - Comments note tight coupling with `FunctionLoweringInfo`; mismatches between the bitvector and `StatepointStackSlots` are treated as invariants.
  - `setLocation` forbids reassignment, so duplicate/late updates must be handled carefully by callers.
- Study notes:
  - This header is small but explains the model behind the `.cpp`: one map for value-to-location, one reusable slot pool, one pending-relocate list for asserts.
