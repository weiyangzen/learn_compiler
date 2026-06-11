# Research: sources/llvm-project/llvm/lib/Target/CSKY/Disassembler/CSKYDisassembler.cpp

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/Disassembler/CSKYDisassembler.cpp`
- Purpose: implements instruction decoding from bytes to `MCInst`.
- Important symbols/configuration: register decoder tables for GPR/FPR classes, many operand decoders (`decodeUImmOperand`, `decodeSImmOperand`, `DecodeRegSeqOperand*`, `decodeLRW16Imm8`, `decodeJMPIXImmOperand`), FPUv3 table probing in `decodeFPUV3Instruction`, and top-level `getInstruction`.
- Dependencies: generated decoder tables from `CSKYGenDisassemblerTables.inc`, register definitions from generated headers, and feature bits from `MCSubtargetInfo`.
- Integration role: inverse of code emission/TableGen encodings. It decides 16-bit vs 32-bit decode by inspecting the top two bits of the first halfword, tries FPUv3 tables first for 32-bit instructions, and applies one post-decode fixup for `INS32`.
- Risks: the 16/32-bit split and FPUv3 predecode heuristic are architecture-critical. The manual `INS32` operand rewrite implies the raw table encoding shape does not match the printed semantic operand directly.
- Study notes: the register-sequence decoders mirror the `regseq` operand definitions in TableGen; comparing both sides is a good way to understand encoded register-list operands.
