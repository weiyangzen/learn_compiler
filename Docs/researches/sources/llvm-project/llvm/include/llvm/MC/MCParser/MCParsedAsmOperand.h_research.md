# Research: sources/llvm-project/llvm/include/llvm/MC/MCParser/MCParsedAsmOperand.h

Source group: `group-006221-b5227fef6892`
Grouped report: `Docs/researches/groups/group-006221-b5227fef6892_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCParser/MCParsedAsmOperand.h`
- Purpose and key symbols: abstract parsed-operand interface between target parsers and instruction matchers. Carries MS inline-asm metadata (`MCOperandNum`, `Constraint`) and requires subclasses to report token/imm/reg/mem kind, register value, locations, and debug printing.
- Integration, risks, study notes: target parsers own concrete subclasses; matchers and diagnostics consume only this interface. MS inline-asm-specific helpers (`needAddressOf`, `isOffsetOfLocal`) show that parsed operands may encode semantic lowering hints, not just syntax.
