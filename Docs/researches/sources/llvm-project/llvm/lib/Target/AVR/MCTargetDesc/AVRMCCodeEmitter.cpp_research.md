# Research: sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCCodeEmitter.cpp

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCCodeEmitter.cpp`
Purpose: encodes `MCInst`s to AVR machine code and emits fixups for unresolved operands.
Important symbols/configuration: `addFixup`, `loadStorePostEncoder()` for AVR’s irregular LD/ST bit, `encodeRelCondBrTarget`, `encodeMemri`, `encodeComplement`, `encodeImm`, `encodeCallTarget`, `getExprOpValue`, `getMachineOpValue`, `encodeInstruction()`.
Dependencies: generated `AVRGenMCCodeEmitter.inc`, `AVRMCExpr`, `AVRFixupKinds`, MC fixup/encoding APIs.
Integration role: main MC lowering step from symbolic instructions to bytes-plus-relocations.
Risks: manual post-encoding of load/store is fragile; expression handling intentionally treats pre-wrapped `AVRMCExpr` differently to avoid double-fixup bugs.
Study notes: good companion to disassembler and asm backend when studying exact instruction encodings.
