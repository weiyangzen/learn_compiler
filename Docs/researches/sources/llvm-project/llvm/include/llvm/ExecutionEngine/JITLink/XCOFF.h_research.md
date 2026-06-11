# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/XCOFF.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/XCOFF.h`
- Purpose: generic XCOFF frontend for JITLink. Important symbols are `createLinkGraphFromXCOFFObject` and `link_XCOFF`.
- Dependencies / integration: same role as the generic ELF/COFF/MachO facades. Risks and study notes: declarative only.
