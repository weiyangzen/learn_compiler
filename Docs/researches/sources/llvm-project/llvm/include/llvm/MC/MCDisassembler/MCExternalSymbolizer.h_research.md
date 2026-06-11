# Research: sources/llvm-project/llvm/include/llvm/MC/MCDisassembler/MCExternalSymbolizer.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCDisassembler/MCExternalSymbolizer.h`
Purpose: `MCSymbolizer` implementation backed by C API callbacks. Important symbols: `MCExternalSymbolizer`, callback fields `LLVMOpInfoCallback`, `LLVMSymbolLookupCallback`, and overrides for symbolic operands/comments. Dependencies: `llvm-c/DisassemblerTypes.h`, `MCRelocationInfo`, `MCInst`. Integration role: bridges libLLVM disassembly to external clients that want custom symbol lookup without reimplementing target disassemblers. Risks/study notes: callback-driven design pushes correctness and lifetime concerns to the embedding application.
