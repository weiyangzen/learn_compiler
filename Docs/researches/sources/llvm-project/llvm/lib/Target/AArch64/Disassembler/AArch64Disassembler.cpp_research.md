# Research: sources/llvm-project/llvm/lib/Target/AArch64/Disassembler/AArch64Disassembler.cpp

Source group: `group-006423-c59d32b13067`
Grouped report: `Docs/researches/groups/group-006423-c59d32b13067_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/Disassembler/AArch64Disassembler.cpp`
- Implements the AArch64 MC disassembler front-end plus a large set of hand-written operand/instruction decoders that complement generated decoder tables from `AArch64GenDisassemblerTables.inc`.
- Important symbols: `DecodeSimpleRegisterClass` is the core register-decoding helper; many specialized decoders handle register banks, immediates, branches, load/store forms, SVE/SME classes, pstate/system operands, pointer-auth loads, and tied/writeback operand patterns. `AArch64Disassembler::getInstruction` reads exactly 4 bytes, decodes little-endian 32-bit instructions, and tries primary then fallback decoder tables.
- Dependencies are MC-layer heavy: `MCDisassembler`, `MCDecoder`, `MCInst`, `MCRegisterInfo`, `MCSubtargetInfo`, `TargetRegistry`, `AArch64AddressingModes`, `AArch64BaseInfo`, target info/MC target desc, plus the generated instruction/disassembler tables.
- Integration role: this is the translation layer from raw instruction bits to `MCInst` operands/opcodes, including symbolic-operand hooks via `tryAddingSymbolicOperand`; `LLVMInitializeAArch64Disassembler` registers disassemblers and symbolizers for LE/BE/AArch64_32/ARM64 variants.
- Risks/study notes: correctness depends on many architecture-specific reserved/unpredictable encodings returning `Fail` or `SoftFail` exactly right; the file mixes generic decode helpers with opcode-specific semantic checks, so regressions often come from subtle operand aliasing, writeback hazards, or feature-gated system/SVE/SME encodings rather than tablegen alone.
