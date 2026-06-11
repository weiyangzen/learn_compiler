# Research: sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64InstPrinter.cpp

Source group: `group-006426-1ff156981943`
Grouped report: `Docs/researches/groups/group-006426-1ff156981943_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64InstPrinter.cpp`
- **Purpose / symbols:** Implements `AArch64InstPrinter` and `AArch64AppleInstPrinter`, converting `MCInst` to textual assembly. The core entrypoint is `printInst`, which prefers human-facing aliases over raw opcodes for system instructions, bitfield ops, `mov`-family immediates, range prefetch, vector list forms, SVE/SME operands, barriers, and labels.
- **Dependencies / integration:** Relies heavily on `AArch64AddressingModes`, `AArch64BaseInfo`, `MCInstPrinter`, generated asm writers (`AArch64GenAsmWriter*.inc`), and lookup tables like `AArch64PRFM`, `AArch64SysReg`, `AArch64TLBI`, `AArch64SVEPredPattern`. It is the text-facing half of MC lowering: the code emitter encodes bits, this file reconstructs canonical or dialect-specific syntax.
- **Risks / study notes:** Large alias-precedence chains are correctness-sensitive; a small ordering change can alter disassembly stability. The Apple printer has bespoke formatting for `tbl/tbx` and large `Ld/St N` opcode tables, so dialect drift is a maintenance risk. Good study anchors are `printInst`, `printSysAlias`, `printVectorList`, and the `LdStNInstrDesc` table.
