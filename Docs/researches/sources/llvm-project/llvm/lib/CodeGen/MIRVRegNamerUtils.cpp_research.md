# Research: sources/llvm-project/llvm/lib/CodeGen/MIRVRegNamerUtils.cpp

Source group: `group-006288-fe4c3932567e`
Grouped report: `Docs/researches/groups/group-006288-fe4c3932567e_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MIRVRegNamerUtils.cpp`
- Purpose: utility implementation for deterministic-ish MIR virtual-register renaming, mainly by deriving names from defining-instruction structure. `renameInstsInMBB` scans one block, collects virtual defs, and remaps them to freshly created named vregs.
- Important symbols/config: `UseStableNamerHash` toggles between `stableHashValue(...)` and a custom ad hoc operand hash. `getInstructionOpcodeHash` is the naming core; `getVRegRenameMap` adds `__<counter>` suffixes to resolve collisions; `doVRegRenaming` calls `MachineRegisterInfo::replaceRegWith`.
- Dependencies/integration: depends on `MachineRegisterInfo`, `MachineStableHash`, and `MachineOperand`/`MachineInstr` structure. `createVirtualRegisterWithLowerName` preserves register class or generic type while forcing lowercase names.
- Risks/study notes: the non-stable hash path deliberately maps many operand kinds to `0`, so collisions are expected and correctness relies on suffixing, not uniqueness of the hash. The scan skips stores and branches and only hashes uses plus memoperands, so names reflect a limited semantic slice rather than full instruction identity.
