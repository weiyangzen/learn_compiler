# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldCOFFI386.h

Source group: `group-006339-620cba4c5685`
Grouped report: `Docs/researches/groups/group-006339-620cba4c5685_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldCOFFI386.h`
- Purpose: COFF/i386 relocation support for 32-bit x86.
- Important symbols/configuration: `getMaxStubSize()` returns 8-byte jump stub budget; `processRelocationRef` handles `DIR32`, `DIR32NB`, `REL32`, `SECTION`, `SECREL`; `resolveRelocation` writes 16/32-bit fixups.
- Dependencies: `RuntimeDyldCOFF`, COFF object APIs, relocation constants.
- Integration role: maps COFF relocations into section-based or external-symbol relocation lists, including DLL import indirection via `getDLLImportOffset`.
- Risks: `DIR32NB` approximates image base with `Sections[0].getLoadAddress()`, which is noted implicitly in the implementation and can be fragile. The external-symbol path uses a synthetic `SectionA == -1` convention that consumers must honor consistently.
- Study notes: compared with x86_64/AArch64 this backend is simpler: no EH-frame work and no branch-stub synthesis except inherited DLL import support.
