# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRMCInstLower.h

Source group: `group-006492-acac7542bbea`
Grouped report: `Docs/researches/groups/group-006492-acac7542bbea_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRMCInstLower.h`
- Purpose: declaration for the MC lowering helper class.
- Important symbols: `AVRMCInstLower`, `lowerInstruction`, and `lowerSymbolOperand`; stores `MCContext` and `AsmPrinter` references.
- Integration role: used by the AVR asm printer path to convert machine instructions into MC form just before printing/encoding.
- Dependencies: includes `AVRSubtarget.h` because symbol lowering needs subtarget feature inspection.
- Study notes: this header is mostly a thin interface; the interesting policy is entirely in the `.cpp`.
