# Research: sources/llvm-project/llvm/include/llvm/Bitcode/LLVMBitCodes.h

Source group: `group-006167-d295c5456bf4`
Grouped report: `Docs/researches/groups/group-006167-d295c5456bf4_research.md`

## `sources/llvm-project/llvm/include/llvm/Bitcode/LLVMBitCodes.h`
- Purpose: permanent enum catalog for LLVM IR bitcode block IDs, record codes, attribute codes, opcode encodings, summary records, and related wire-format constants.
- Key symbols: large enum families such as `BlockIDs`, `ModuleCodes`, `TypeCodes`, `MetadataCodes`, `ConstantsCodes`, `FunctionCodes`, `AttributeKindCodes`, `ComdatSelectionKindCodes`, plus serialized opcode/flag enums.
- Integration/risk/study: this is the wire-format contract between reader and writer; comments document legacy/deprecated codes that must remain readable, so appending-only evolution is the core maintenance rule.
