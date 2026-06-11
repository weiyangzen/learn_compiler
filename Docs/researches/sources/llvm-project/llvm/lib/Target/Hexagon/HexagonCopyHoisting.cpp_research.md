# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonCopyHoisting.cpp

Source group: `group-006503-71c03ed920b3`
Grouped report: `Docs/researches/groups/group-006503-71c03ed920b3_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonCopyHoisting.cpp`
Purpose: hoists identical `COPY` instructions from all successors of a predecessor block into the predecessor itself, reducing duplication.

Important symbols/configuration:
- Hidden CLI filter `cphoistfn` restricts the pass to one function by name.
- `CopyMIList`: per-basic-block `DenseMap<(SrcReg,DstReg), MachineInstr*>` for discovered copy instructions.
- Core methods:
  - `collectCopyInst` / `addMItoCopyList`: gather candidate copies.
  - `analyzeCopy`: checks whether a predecessor’s successors all start with the same hoistable copy.
  - `isSafetoMove`: verifies the copy’s dest has no prior def/use in the successor and source has no prior def.
  - `moveCopyInstr`: splices one copy to predecessor end and erases duplicates in sibling successors.

Dependencies/integration:
- Requires and preserves `SlotIndexesWrapperPass`, `LiveIntervalsWrapperPass`, and `MachineDominatorTreeWrapperPass`.
- Reanalyzes `SlotIndexes` and `LiveIntervals` after changes.
- Uses only virtual `IntRegs` copies; physical registers and non-int classes are ignored.

Integration role:
- This is a late machine CFG cleanup pass for Hexagon-specific copy traffic, likely especially useful after PHI lowering or predecessor/successor copy insertion.
- It only considers blocks with `succ_size() >= 2` and successors that each have a single predecessor; it refuses EH pads and address-taken blocks.

Risks:
- In `runOnMachineFunction`, the outer loop only inspects blocks with `pred_size() == 1`, then calls `analyzeCopy` on that sole predecessor. That means a predecessor is analyzed only if one of its successors has single-predecessor form; profitable cases may be skipped.
- `moveCopyInstr` erases copies from `drop_begin(DestBB->successors())`, assuming the moved `MI` came from the first successor encountered by `analyzeCopy`; that coupling is implicit.
- Safety checks are local to instructions before the copy inside each successor; no broader profitability/cycle model is used.

Study notes:
- This pass is structurally simple: collect local copies, then detect “same copy in every successor” diamonds/fanouts.
- Because it updates liveness after mutation, it is intended to preserve downstream register allocation/scheduling invariants rather than reasoning about them manually.
