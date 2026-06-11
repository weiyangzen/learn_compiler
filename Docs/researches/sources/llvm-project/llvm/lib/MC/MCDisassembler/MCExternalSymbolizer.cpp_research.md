# Research: sources/llvm-project/llvm/lib/MC/MCDisassembler/MCExternalSymbolizer.cpp

Source group: `group-006357-44c6dcd3c9d0`
Grouped report: `Docs/researches/groups/group-006357-44c6dcd3c9d0_research.md`

## `sources/llvm-project/llvm/lib/MC/MCDisassembler/MCExternalSymbolizer.cpp`
`MCExternalSymbolizer` converts callback-provided relocation/symbol info into `MCExpr` operands and optional comments, primarily through `tryAddingSymbolicOperand()` and `tryAddingPcLoadReferenceComment()`. It depends on the C disassembler callback ABI (`LLVMOpInfo1`, reference type enums), `MCContext` symbol creation, `MCExpr` builders, and `MCRelocationInfo::createExprForCAPIVariantKind()`. Key risks are heuristic symbol guessing when relocation info is absent, truncating add/sub constants to `int` in some paths, and strict callback contract dependence; the factory `createMCSymbolizer()` simply wires this implementation in.
