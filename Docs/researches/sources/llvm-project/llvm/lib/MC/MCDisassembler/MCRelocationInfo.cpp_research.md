# Research: sources/llvm-project/llvm/lib/MC/MCDisassembler/MCRelocationInfo.cpp

Source group: `group-006357-44c6dcd3c9d0`
Grouped report: `Docs/researches/groups/group-006357-44c6dcd3c9d0_research.md`

## `sources/llvm-project/llvm/lib/MC/MCDisassembler/MCRelocationInfo.cpp`
This is the default relocation-info shim for symbolic disassembly. `MCRelocationInfo::createExprForCAPIVariantKind()` only accepts `LLVMDisassembler_VariantKind_None`, otherwise returns `nullptr`, and `createMCRelocationInfo()` always constructs the base implementation. Integration-wise it is the minimal target-agnostic fallback under `MCExternalSymbolizer`; the main implication is that variant/special relocation spellings require target overrides or symbolization will fail.
