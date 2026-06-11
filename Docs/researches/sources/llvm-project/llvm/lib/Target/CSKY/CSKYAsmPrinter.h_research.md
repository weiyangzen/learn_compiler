# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYAsmPrinter.h

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYAsmPrinter.h`
Purpose: declaration of the CSKY asm-printer implementation. Important symbols/state: `MCInstLowering`, `Subtarget`, `TII`, `InConstantPool`, `MCP`, and overrides for emission and inline-asm operand printing. Integration role: interface for the printer logic in the `.cpp`, with explicit suppression of generic `emitConstantPool()`.
