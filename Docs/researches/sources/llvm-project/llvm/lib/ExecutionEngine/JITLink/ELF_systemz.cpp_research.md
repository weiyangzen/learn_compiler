# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_systemz.cpp

Source group: `group-006332-235fce3fb8b3`
Grouped report: `Docs/researches/groups/group-006332-235fce3fb8b3_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_systemz.cpp`
- Purpose: SystemZ ELF backend with GOT/PLT/TLS-desc support, EH-frame handling, and GOT-base symbol synthesis.
- Important symbols/config: `TLSInfoTableManager_ELF_systemz` rewrites `RequestTLSDescInGOTAndTransformToDelta64FromGOT` into `Delta64FromGOT` against synthesized TLS info entries; `ELFJITLinker_systemz::getOrCreateGOTSymbol` resolves or creates `_GLOBAL_OFFSET_TABLE_`.
- Dependencies: `systemz.h`, `DWARFRecordSectionSplitter`, `DefineExternalSectionStartAndEndSymbols`, `EHFrameSupportImpl`, generic ELF builder/linker code.
- Integration role: builder accepts only `ELF64BE`/`Triple::systemz`, maps RELA relocations to SystemZ edge kinds including GOT-base, GOT-entry, PLT-relative, and TLS general-dynamic forms. Linker adds EH-frame passes, mark-live, GOT/PLT/TLS table build, external section symbol resolution, and a pre-fixup optimizer.
- Risks: `R_390_TLS_GDCALL` falls through with no kind assignment but still proceeds to edge creation, which looks suspicious from the visible code; unsupported relocations error immediately; only big-endian SystemZ is handled.
- Study notes: unlike x86/x86_64/AArch64, GOT-base-relative relocations are first-class edge kinds here, so the late-created GOT symbol is part of normal fixup semantics.
