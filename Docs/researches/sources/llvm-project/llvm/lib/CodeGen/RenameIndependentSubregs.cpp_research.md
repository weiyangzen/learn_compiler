# Research: sources/llvm-project/llvm/lib/CodeGen/RenameIndependentSubregs.cpp

Source group: `group-006302-8067bb8e4224`
Grouped report: `Docs/researches/groups/group-006302-8067bb8e4224_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RenameIndependentSubregs.cpp`
- Purpose: splits a virtual register with independent subregister live components into multiple vregs, reducing artificial interference caused by unrelated sublane lifetimes sharing one register number.
- Important symbols: `findComponents` builds connected components per subrange via `ConnectedVNInfoEqClasses` and merges them across operands with `IntEqClasses`; `rewriteOperands`, `distribute`, and `computeMainRangesFixFlags` then rewrite MIR and rebuild intervals.
- Dependencies: requires `LiveIntervals`, `SlotIndexes`, subregister liveness in `MachineRegisterInfo`, target lane masks via `TargetRegisterInfo`, and helper utilities such as `DistributeRange` and `findPHICopyInsertPoint`.
- Integration role: preserves CFG, `LiveIntervals`, and `SlotIndexes` after updating them in place; the pass iterates existing vregs only, assuming newly created ones cannot need further splitting.
- Risks: correctness is tightly coupled to lane-mask reasoning, PHI/live-in repair with inserted `IMPLICIT_DEF`s, and post-rewrite undef/dead flag fixes; tied operands require iterator restart because MRI operand iterators are invalidated by rewriting.
- Study notes: the central idea is “equivalence classes of value-number components across subranges,” not just disconnected segments in one range; the main range is reconstructed from subranges after all rewrites.
