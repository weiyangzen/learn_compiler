# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF_loongarch.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF_loongarch.h`
- Purpose: ELF/LoongArch target entry points plus a relaxation-pass factory. Important symbols are `createLinkGraphFromELFObject_loongarch`, `link_ELF_loongarch`, and `createRelaxationPass_ELF_loongarch`.
- Dependencies / integration: integrates target parsing/linking with post-allocation linker relaxation support. Risks and study notes: relaxation is explicit and optional, so pipeline ordering matters.
