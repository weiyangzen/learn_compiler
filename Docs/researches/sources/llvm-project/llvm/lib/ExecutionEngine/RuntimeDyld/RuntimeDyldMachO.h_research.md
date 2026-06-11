# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldMachO.h

Source group: `group-006339-620cba4c5685`
Grouped report: `Docs/researches/groups/group-006339-620cba4c5685_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldMachO.h`
- Purpose: Mach-O-specific `RuntimeDyldImpl` layer plus a CRTP base for target implementations.
- Important symbols/configuration: `EHFrameRelatedSections`, `UnregisteredEHFrameSections`, `getRelocationEntry`, `processScatteredVANILLA`, `getRelocationValueRef`, `makeValueAddendPCRel`, `populateIndirectSymbolPointersSection`, and `RuntimeDyldMachOCRTPBase`.
- Dependencies: `RuntimeDyldImpl`, `llvm/Object/MachO.h`, Mach-O relocation enums, and LLVM formatting/debug infrastructure.
- Integration role: defines the common contract concrete Mach-O targets implement through `finalizeSection`, relocation parsing, and relocation resolution, while CRTP centralizes EH-frame handling.
- Risks: `getRelocationEntry` intentionally leaves addend decoding target-specific; callers must fill it correctly. The split between symbol-relative and section-relative `RelocationValueRef` handling is easy to misuse.
- Study notes: read this before the target headers; it explains the common “parse relocation -> compute `RelocationValueRef` -> maybe make PC-relative -> queue relocation” pattern reused across Mach-O backends.
