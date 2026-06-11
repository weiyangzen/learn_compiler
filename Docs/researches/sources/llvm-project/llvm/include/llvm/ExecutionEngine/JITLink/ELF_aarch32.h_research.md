# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF_aarch32.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF_aarch32.h`
- Purpose: ELF/arm-thumb target entry points. Important symbols are `createLinkGraphFromELFObject_aarch32` and `link_ELF_aarch32`.
- Dependencies / integration: includes the shared `aarch32.h` relocation / stub utility layer. Risks and study notes: header only exposes the target hook points; ARM/Thumb fixup complexity is delegated to the utility header.
