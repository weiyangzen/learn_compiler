# Research: sources/llvm-project/llvm/lib/ObjCopy/MachO/MachOObject.h

Source group: `group-006365-e54099ea5cc3`
Grouped report: `Docs/researches/groups/group-006365-e54099ea5cc3_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/MachO/MachOObject.h`
- Purpose: declaration of the Mach-O objcopy object model: headers, load commands, sections, symbols, relocations, opaque LINKEDIT payloads, and the mutation API on `Object`.
- Important symbols/config:
  - Structural types: `MachHeader`, `LoadCommand`, `Section`, `SymbolEntry`, `RelocationInfo`, `Object`.
  - Tables/payloads: `SymbolTable`, `IndirectSymbolTable`, `StringTable`, `RebaseInfo`, `BindInfo`, `WeakBindInfo`, `LazyBindInfo`, `ExportInfo`, `LinkData`.
  - Convenience APIs: `Section::getType`, `isBssSection`, `hasValidOffset`; `LoadCommand::getSegmentName/getSegmentVMAddr`; `Object::removeSections/removeLoadCommands/addSegment`.
- Dependencies/integration:
  - Uses LLVM Mach-O format structs plus `StringSaver`/`BumpPtrAllocator` to own content for newly added sections.
  - Designed to keep many LINKEDIT structures opaque (`ArrayRef<uint8_t>`) rather than fully parsed.
- ABI/binary-tooling details:
  - `RelocationInfo` includes endian-sensitive helpers for the packed 24-bit symbol number in plain relocations.
  - `SymbolEntry` exposes Mach-O-specific concepts such as `N_EXT`, `N_UNDF`, and Swift-symbol detection.
  - `Section::hasValidOffset()` treats zerofill sections and `OriginalOffset == 0` as non-file-backed.
- Risks:
  - Many fields are raw/shallow references (`StringRef`, `ArrayRef`), so storage ownership matters.
  - Opaque LINKEDIT payloads are preserved but not semantically updated here.
  - `CanonicalName` format is relied on across the Mach-O objcopy path; malformed names are handled elsewhere, not at type level.
- Study notes:
  - This layer is intentionally less normalized than the ELF model; many Mach-O payloads are copied through rather than reconstructed.
  - `NewSectionsContents` is the local ownership mechanism that keeps added/updated section bytes alive.
