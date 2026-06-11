# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF_aarch64.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/ELF_aarch64.h`
- Purpose: ELF/aarch64 target entry points. Important symbols are `createLinkGraphFromELFObject_aarch64` and `link_ELF_aarch64`.
- Dependencies / integration: pairs generic ELF object ingestion with aarch64-specific relocation / GOT / stub behavior supplied elsewhere. Risks and study notes: API is thin; study with `aarch64.h` for actual semantics.
