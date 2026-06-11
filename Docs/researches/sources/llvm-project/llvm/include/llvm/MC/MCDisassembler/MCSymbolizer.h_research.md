# Research: sources/llvm-project/llvm/include/llvm/MC/MCDisassembler/MCSymbolizer.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCDisassembler/MCSymbolizer.h`
Purpose: abstract API for converting decoded immediates into symbolic operands/comments. Important symbols: `MCSymbolizer`, pure virtual `tryAddingSymbolicOperand` and `tryAddingPcLoadReferenceComment`, optional `getReferencedAddresses`, ownership of `MCRelocationInfo`. Dependencies: `MCInst`, `MCContext`, relocation info, `ArrayRef<uint64_t>`. Integration role: decouples raw target decoding from object/symbol knowledge, enabling retries with synthetic labels. Risks/study notes: interface is intentionally low-level and target disassemblers still need to know when to call it; unresolved referenced-address collection supports multi-pass disassembly strategies.
