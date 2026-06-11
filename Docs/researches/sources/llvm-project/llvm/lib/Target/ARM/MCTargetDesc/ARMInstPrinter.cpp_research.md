# Research: sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMInstPrinter.cpp

Source group: `group-006488-1644c502fdcb`
Grouped report: `Docs/researches/groups/group-006488-1644c502fdcb_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMInstPrinter.cpp`
- Purpose: renders ARM/Thumb `MCInst` objects into assembly syntax, including aliases, canonical mnemonics, addressing modes, predicate suffixes, special register names, vector lists, and immediates.
- Important symbols: `printInst` handles many manual special cases before falling back to TableGen-generated `printInstruction`/`printAliasInstr`; helpers such as `printOperand`, `printAddrMode*`, `printModImmOperand`, `printMSRMaskOperand`, and vector-list printers encode ARM syntax details.
- Dependencies: `ARMAddressingModes.h`, `ARMBaseInfo.h`, generated `ARMGenAsmWriter.inc`, `MCInstPrinter`, `MCInstrInfo`, `MCRegisterInfo`, and system-register lookup utilities from `Utils/ARMBaseInfo.h`.
- Integration role: turns encoded/decoded MC operands back into user-facing GNU-style ARM syntax; also supports address-style branch printing and verbose comments through base `MCInstPrinter` features.
- Notable behavior: canonicalizes some instructions into preferred aliases (`push/pop/vpush/vpop`, `TSB`, special `t2DSB` cases, MOV-shift forms); merges decoded register pairs for `LDREXD`/`STREXD`-family instructions to match table definitions; prints Thumb literals and ADR offsets with ARM-specific signed formatting conventions.
- Risks/study notes: many helpers assume exact operand layouts from TableGen instruction defs; several paths treat `INT32_MIN` specially to preserve `#-0` formatting, which is easy to miss in refactors; register-list printing asserts sorted operands for most instructions.
