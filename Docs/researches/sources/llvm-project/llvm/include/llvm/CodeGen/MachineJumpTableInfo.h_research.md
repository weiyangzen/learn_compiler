# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineJumpTableInfo.h

Source group: `group-006176-5512f4f27b7d`
Grouped report: `Docs/researches/groups/group-006176-5512f4f27b7d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineJumpTableInfo.h`
- Purpose: owns machine-level jump table metadata for lowered switches inside a `MachineFunction`.
- Important symbols: `MachineJumpTableEntry` stores destination `MachineBasicBlock*`s plus inferred `MachineFunctionDataHotness`; `MachineJumpTableInfo::JTEntryKind` encodes emission formats such as block addresses, gp-relative forms, label differences, inline entries, and target-custom 32-bit entries; mutation APIs include `createJumpTableIndex`, `RemoveJumpTable`, `RemoveMBBFromJumpTables`, `ReplaceMBBInJumpTables`, and hotness update.
- Dependencies: forward-declared `DataLayout`, `raw_ostream`, `MachineBasicBlock`, and hotness enum; printing is handled elsewhere.
- Integration role: bridges MIR jump-table operands (`MO_JumpTableIndex`) to target/object emission decisions and CFG maintenance.
- Risks: removal is logical (`MBBs.clear()`) rather than structural deletion, so clients must treat empty entries as dead; block replacement/removal must stay synchronized with CFG rewrites.
- Study notes: connect this with `MachineOperand::MO_JumpTableIndex` and `MachinePointerInfo::getJumpTable`; entry kind directly affects emitted relocations and PIC strategy.
