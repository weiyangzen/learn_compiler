# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64RedundantCopyElimination.cpp

Source group: `group-006407-b136207115c3`
Grouped report: `Docs/researches/groups/group-006407-b136207115c3_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64RedundantCopyElimination.cpp`
- Purpose: Removes redundant machine copies or move-immediates when a predecessor branch/compare proves a physical register already has a known constant value on entry to a block.
- Important symbols: `AArch64RedundantCopyEliminationImpl`, `knownRegValInBlock`, `optimizeBlock`, `RegImm`, `NumCopiesRemoved`. Handles CBZ/CBNZ-derived zero facts, equality-branch facts from NZCV-setting ops, and compare-against-immediate cases.
- Dependencies: Uses `MachineRegisterInfo`, `TargetRegisterInfo`, `LiveRegUnits`, `optimizeTerminators`, and AArch64 opcode knowledge for compares, conditional branches, copies, and move-immediates.
- Integration role: Post-RA block-local optimization. It also repairs liveness by adding live-ins and conservatively clearing kill flags around changed regions.
- Risks: Conservative but delicate. It only handles single-predecessor blocks with a predecessor that ends in a 2-way conditional branch, ignores unsupported NZCV producers, and must reason about sub/super-register relationships and implicit defs on move-immediates.
- Study notes: The pass proves facts from control flow first, then extends them backward through copies in the predecessor, then deletes matching copies/moves in the successor until facts are clobbered.
