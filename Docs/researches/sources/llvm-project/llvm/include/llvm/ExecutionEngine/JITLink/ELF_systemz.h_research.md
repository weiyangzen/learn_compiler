# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF_systemz.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF_systemz.h`
- Purpose: ELF/SystemZ target entry points. Important symbols are `createLinkGraphFromELFObject_systemz` and `link_ELF_systemz`.
- Dependencies / integration: provides target-specific parser/linker hooks atop the shared graph API. Risks and study notes: no inline relocation rules here.
