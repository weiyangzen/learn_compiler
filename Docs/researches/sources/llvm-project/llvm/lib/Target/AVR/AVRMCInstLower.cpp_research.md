# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRMCInstLower.cpp

Source group: `group-006492-acac7542bbea`
Grouped report: `Docs/researches/groups/group-006492-acac7542bbea_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRMCInstLower.cpp`
- Purpose: lowers `MachineInstr`/`MachineOperand` into `MCInst`/`MCOperand` for asm/object emission.
- Important symbols: `lowerInstruction` handles operand-type translation and skips implicit registers/register masks; `lowerSymbolOperand` interprets `AVRII::MO_LO`, `MO_HI`, `MO_NEG` and wraps symbols in AVR-specific `AVRMCExpr` relocation modifiers, with special handling for function symbols in program memory (`PM_LO8`, `PM_HI8`, or `*_GS` for extended-call devices).
- Integration role: final bridge from machine backend to MC layer; it preserves target flags that were attached earlier in instruction selection/asm printing paths.
- Dependencies: `AVRInstrInfo.h` for `AVRII::TOF`, `AVRSubtarget` for `hasEIJMPCALL()`, `AVRMCAsmInfo.h`/`AVRMCExpr`, `AsmPrinter`, and symbol mangling support.
- Risks: relocation correctness depends on consistent use of target flags upstream. Function-vs-data symbol distinction changes relocation kind, so misclassified operands could break code generation for flash/program-memory accesses.
- Study notes: small file, but essential for understanding how low/high-byte relocations for AVR addresses actually reach emitted assembly/object code.
