# Research: sources/llvm-project/llvm/lib/Target/Lanai/Disassembler/LanaiDisassembler.cpp

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/Disassembler/LanaiDisassembler.cpp`
- Purpose: Lanai MC disassembler from bytes to `MCInst`.
- Important symbols: `GPRDecoderTable`, operand decoders (`DecodeGPRRegisterClass`, `decodeRiMemoryValue`, `decodeRrMemoryValue`, `decodeSplsValue`, `decodeBranch`, `decodePredicateOperand`), `readInstruction32`, `PostOperandDecodeAdjust`, and generated `LanaiGenDisassemblerTables.inc`.
- Dependencies/integration: big-endian 32-bit instruction read, Lanai ALU pre/post-op encoding fixup, symbolic-operand recovery via `tryAddingSymbolicOperand`.
- Risks/study notes: decode path depends on post-fixup to reconstruct PQ/pre/post semantics not directly emitted by generated tables; branch decode adds `Insn + Address`, so understanding encoded offset convention matters.
