# Research: sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/LanaiMCCodeEmitter.cpp

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/LanaiMCCodeEmitter.cpp`
Purpose: encodes Lanai `MCInst` into 32-bit machine words and records fixups. Important symbols: `FixupKind`, `getMachineOpValue`, `getRiMemoryOpValue`, `getRrMemoryOpValue`, `getSplsOpValue`, `getBranchTargetOpValue`, `adjustPqBits*`, `encodeInstruction`. Dependencies/integration: depends on generated `LanaiGenMCCodeEmitter.inc`, `LPAC` ALU encoding, base-info register numbering, and fixup kinds; writes big-endian words. Risks/study notes: memory operand encoding assumes fixed operand ordering and only certain ALU modes; symbolic RI/SPLS operands create fixups but raw encoding remains zero, so relocation handling is mandatory for correctness.
