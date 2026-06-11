# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFMCInstLower.h

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFMCInstLower.h`
Declares the lightweight lowering helper used by the asm printer path. The class is just a context/printer wrapper plus methods for lowering an instruction and symbol operands. Its role is architectural separation: target-specific operand-to-MC translation stays out of the printer itself. There is little policy here beyond the API boundary.
