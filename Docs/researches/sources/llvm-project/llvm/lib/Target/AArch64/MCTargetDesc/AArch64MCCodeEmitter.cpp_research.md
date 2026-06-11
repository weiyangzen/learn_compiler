# Research: sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64MCCodeEmitter.cpp

Source group: `group-006426-1ff156981943`
Grouped report: `Docs/researches/groups/group-006426-1ff156981943_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64MCCodeEmitter.cpp`
- **Purpose / symbols:** Implements `AArch64MCCodeEmitter`, which converts `MCInst` operands into encoded instruction bits and emits `MCFixup`s for relocatable pieces. Key helpers cover ADR/ADRP, branches, load/store imm12, add/sub imm12, MOVW relocations, vector shifters, SVE immediates, special register classes, and post-encoding fixups like `fixMOVZ`.
- **Dependencies / integration:** Uses generated `AArch64GenMCCodeEmitter.inc`, fixup kinds from `AArch64FixupKinds.h`, specifiers from `AArch64MCAsmInfo.h`, and `MCContext` register encodings. This is the assembler-side binary encoder paired with the inst printer’s textual decoder.
- **Risks / study notes:** Immediate encodings often mix semantic bits and relocation bits; helpers like `getAddSubImmOpValue` and `fixMOVZ` show how specifiers influence instruction fields even before linking. `encodeInstruction` has special non-instruction cases (`TLSDESCCALL`, `SPACE`) that matter for size/accounting without emitting opcode bytes.
