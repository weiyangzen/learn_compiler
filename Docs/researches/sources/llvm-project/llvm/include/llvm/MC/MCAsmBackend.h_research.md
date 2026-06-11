# Research: sources/llvm-project/llvm/include/llvm/MC/MCAsmBackend.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCAsmBackend.h`
Purpose: main target hook surface for fixups, relaxation, nop emission, and object writer creation in the MC assembler pipeline. Important symbols: `MCFixupKindInfo`, abstract `MCAsmBackend`, `applyFixup`, `createObjectTargetWriter`, relaxation hooks (`mayNeedRelaxation`, `fixupNeedsRelaxationAdvanced`, `relaxInstruction`, `relax*` family), and padding feature flags. Dependencies: `MCAssembler`, `MCFragment`, `MCFixup`, `MCValue`, `MCObjectWriter`, endianness support. Integration role: target backend sits between generic `MCAssembler` layout logic and target/object-format specifics. Risks/study notes: many defaults are conservative no-ops; targets that enable advanced relaxation or auto-padding must keep fixup evaluation and fragment mutation consistent across multiple layout iterations.
