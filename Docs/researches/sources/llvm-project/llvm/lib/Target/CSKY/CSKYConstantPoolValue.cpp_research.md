# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYConstantPoolValue.cpp

Source group: `group-006496-27d85c86b6a4`
Grouped report: `Docs/researches/groups/group-006496-27d85c86b6a4_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYConstantPoolValue.cpp`
- Purpose: implements target-specific `MachineConstantPoolValue` subclasses for globals/constants (`CSKYConstantPoolConstant`), external symbols (`CSKYConstantPoolSymbol`), machine basic blocks (`CSKYConstantPoolMBB`), and jump tables (`CSKYConstantPoolJT`).
- Important symbols: `getModifierText` prints relocation modifiers, each subclass provides `Create`, `addSelectionDAGCSEId`, `print`, and `getExistingMachineCPValue`; the base class intentionally leaves direct `getExistingMachineCPValue` unreachable.
- Integration, risks, study notes: these objects are created by ISel lowering for PIC/TLS/constpool address materialization and then deduplicated through `MachineConstantPool`; high-risk detail is `CSKYConstantPoolSymbol` constructing `std::string S` from `strdup(S)`, which leaks the duplicated buffer, and the CSE/dedup key only reflects a subset of fields defined in the header.
