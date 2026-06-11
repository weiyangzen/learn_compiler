# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF.h`
- Purpose: generic ELF frontend for JITLink. Important symbols are `createLinkGraphFromELFObject` and `link_ELF`.
- Dependencies / integration: mirrors the COFF/MachO/XCOFF generic layer, turning relocatable ELF into `LinkGraph` plus default target-policy linking. Risks and study notes: object-buffer lifetime remains external.
