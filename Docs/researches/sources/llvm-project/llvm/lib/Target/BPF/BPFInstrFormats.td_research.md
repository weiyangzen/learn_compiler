# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFInstrFormats.td

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFInstrFormats.td`
Defines the low-level TableGen instruction format building blocks used by the whole BPF backend. Core enums model opcode bitfields (`BPFOpClass`, `BPFArithOp`, `BPFJumpOp`, `BPFWidthModifer`, `BPFModeModifer`, atomic flags), and `InstBPF` fixes the 64-bit instruction layout with shared `Inst` bit assignments. `Pseudo` marks non-encodable machine instructions used during lowering and late expansion. This file is foundational ABI/binary-tooling input: any bitfield change here affects encoding, disassembly, and every instruction definition built on top.
