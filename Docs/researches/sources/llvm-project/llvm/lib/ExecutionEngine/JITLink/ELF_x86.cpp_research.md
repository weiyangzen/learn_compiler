# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_x86.cpp

Source group: `group-006332-235fce3fb8b3`
Grouped report: `Docs/researches/groups/group-006332-235fce3fb8b3_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELF_x86.cpp`
- Purpose: 32-bit x86 ELF backend with REL relocation parsing, GOT/PLT synthesis, and GOT symbol creation.
- Important symbols/config: `getRelocationKind` maps common `R_386_*` relocations to x86 edge kinds; addends are extracted from fixup bytes because ELF/x86 uses `SHT_REL`; `ELFJITLinker_x86::getOrCreateGOTSymbol` attaches `_GLOBAL_OFFSET_TABLE_` to the GOT section when present.
- Dependencies: `x86.h`, `DefineExternalSectionStartAndEndSymbols`, generic ELF builder, generic linker utilities.
- Integration role: `buildTables_ELF_x86` runs post-prune to create GOT/PLT entries; `link_ELF_x86` adds mark-live, table building, and `x86::optimizeGOTAndStubAccesses`.
- Risks: rejects `SHT_RELA`; `R_386_GOT32X` is temporarily treated like plain GOT32 with a TODO for relaxation support; no EH-frame passes are installed here.
- Study notes: compared with x86_64, this backend relies more on reading inline addends from existing instruction/data bytes, and its supported relocation set is relatively small.
