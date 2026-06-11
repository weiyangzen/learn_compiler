# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/MachO_x86_64.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/MachO_x86_64.h`
- Purpose: Mach-O/x86-64 target entry points and EH-frame pass factories. Important symbols are `createLinkGraphFromMachOObject_x86_64`, `link_MachO_x86_64`, `createEHFrameSplitterPass_MachO_x86_64`, and `createEHFrameEdgeFixerPass_MachO_x86_64`.
- Dependencies / integration: same pipeline contract as Mach-O arm64, with default passes inserted only when caller leaves the relevant lists empty. Risks and study notes: these pass-selection semantics are part of the public contract, not just implementation detail.
