# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF_ppc64.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF_ppc64.h`
- Purpose: ELF/ppc64 and ppc64le target entry points. Important symbols are `createLinkGraphFromELFObject_ppc64`, `createLinkGraphFromELFObject_ppc64le`, `link_ELF_ppc64`, and `link_ELF_ppc64le`.
- Dependencies / integration: exposes both endian variants; comments warn big-endian support is not tested. Risks and study notes: endianness materially changes relocation encoding, so the warning is operationally significant.
