# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/XCOFF_ppc64.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/XCOFF_ppc64.h`
- Purpose: XCOFF/ppc64 target entry points. Important symbols are `createLinkGraphFromXCOFFObject_ppc64` and `link_XCOFF_ppc64`.
- Dependencies / integration: provides ppc64-specific XCOFF parser/linker hook layer on top of JITLink. Risks and study notes: details of TOC/call stubs are not here; study with `ppc64.h`.
