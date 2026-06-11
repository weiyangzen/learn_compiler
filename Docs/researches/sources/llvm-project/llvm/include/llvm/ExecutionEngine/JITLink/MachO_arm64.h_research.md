# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/MachO_arm64.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/MachO_arm64.h`
- Purpose: Mach-O/arm64 target entry points and EH-frame pass factories. Important symbols are `createLinkGraphFromMachOObject_arm64`, `link_MachO_arm64`, `createEHFrameSplitterPass_MachO_arm64`, and `createEHFrameEdgeFixerPass_MachO_arm64`.
- Dependencies / integration: documents default-pass insertion behavior for mark-live and GOT/stub construction when caller does not preconfigure passes. Risks and study notes: if a client overrides pass config, it becomes responsible for correctness-critical liveness and indirection setup.
