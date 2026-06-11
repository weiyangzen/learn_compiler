# Research: sources/llvm-project/llvm/include/llvm/CodeGen/CFIInstBuilder.h

Source group: `group-006169-446f08bd21a9`
Grouped report: `Docs/researches/groups/group-006169-446f08bd21a9_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/CFIInstBuilder.h`
- Purpose: helper for creating MIR `CFI_INSTRUCTION` records with correct DWARF register numbering and insertion point handling.
- Important symbols: `CFIInstBuilder`, constructors from `MachineBasicBlock` or pointer, `setInsertPoint`, `insertCFIInst`, and convenience builders like `buildDefCFA`, `buildOffset`, `buildRestore`, `buildEscape`, `buildNegateRAState`.
- Dependencies: `MachineInstrBuilder`, `TargetInstrInfo`, `TargetRegisterInfo`, `MCDwarf`, and cached `TargetOpcode::CFI_INSTRUCTION`.
- Integration role: reduces repeated boilerplate in frame lowering/unwind-info emission code and centralizes the `IsEH` register-numbering choice.
- Risks: uses default-initialized `MIMetadata`, so no debug location is attached. Wrong `IsEH` selection would encode incorrect DWARF register numbers for `.debug_frame` vs `.eh_frame`.
- Study notes: this is purely a construction utility; all emitted instructions become frame indices through `MF.addFrameInst(CFIInst)`.
