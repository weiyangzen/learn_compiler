# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/aarch64.h

Source group: `group-006190-9d537c023d3c`
Grouped report: `Docs/researches/groups/group-006190-9d537c023d3c_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/JITLink/aarch64.h`
- Purpose: shared AArch64 relocation definitions plus substantial inline fixup and GOT/PLT/pointer-auth support. Important symbols are `EdgeKind_aarch64`, instruction classifiers (`isADR`, `isLoadStoreImm12`, etc.), `applyFixup`, pointer/stub creators, `GOTTableManager`, `PLTTableManager`, and pointer-auth lowering helpers.
- Dependencies / integration: directly patches little-endian instruction/data fields in block working memory, creates anonymous pointer blocks and branch stubs, and supports deferred handling of `Pointer64Authenticated` via special passes and allocation actions. Risks and study notes: many relocation kinds assert on exact raw instruction forms, alignment/range checks are pervasive, GOT section creation currently uses `Read|Exec` here, and authenticated pointers are invalid unless lowered before fixup.
