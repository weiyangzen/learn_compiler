# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_aarch64.cpp

Source group: `group-006332-235fce3fb8b3`
Grouped report: `Docs/researches/groups/group-006332-235fce3fb8b3_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_aarch64.cpp`
- Purpose: AArch64 ELF backend with relocation validation, GOT/PLT/TLS descriptor synthesis, EH-frame support, and GOT symbol materialization.
- Important symbols/config: local enum `ELFAArch64RelocationKind` captures ELF relocation classes before mapping to `aarch64` edge kinds; `ELFJITLinker_aarch64::getOrCreateGOTSymbol` resolves or synthesizes `_GLOBAL_OFFSET_TABLE_`; `TLSInfoTableManager_ELF_aarch64` and `TLSDescTableManager_ELF_aarch64` build runtime TLS metadata sections.
- Dependencies: `aarch64` helpers (`applyFixup`, instruction classifiers like `isADR`, `isLoadStoreImm12`), `DWARFRecordSectionSplitter`, `EHFrameSupportImpl`, `DefineExternalSectionStartAndEndSymbols`.
- Integration role: builder converts RELA relocations into validated target edges, often checking the actual instruction encoding before accepting a relocation. `link_ELF_aarch64` adds `.eh_frame` splitting/fixing, live marking, external section symbol resolution, and post-prune GOT/TLS/stub construction.
- Risks: currently asserts only little-endian AArch64 object support; unsupported relocations hard-error; `R_AARCH64_TLSDESC_CALL` is silently ignored as a no-op edge-wise; GOT symbol fallback may bind to first block address if a GOT-relative reference exists but no GOT section is built.
- Study notes: this file uses a two-step relocation model: first classify ELF relocations, then validate opcode shape and convert into generic `aarch64` edge kinds. That validation is central to correctness.
