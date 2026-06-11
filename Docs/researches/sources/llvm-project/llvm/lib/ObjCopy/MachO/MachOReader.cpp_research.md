# Research: sources/llvm-project/llvm/lib/ObjCopy/MachO/MachOReader.cpp

Source group: `group-006366-30fd8b5bf9fc`
Grouped report: `Docs/researches/groups/group-006366-30fd8b5bf9fc_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/MachO/MachOReader.cpp`
- Purpose: deserializes `object::MachOObjectFile` into the mutable `objcopy::macho::Object` model used by Mach-O objcopy.
- Important symbols: `constructSectionCommon` normalizes 32/64-bit section headers; `extractSections` copies section metadata/content/relocations with endianness fixups; `readLoadCommands` records command indexes and payloads via `MachO.def`; `setSymbolInRelocationInfo` resolves relocation targets; `readSwiftVersion` extracts Swift ABI metadata from `__objc_imageinfo`.
- Dependencies/integration: tightly coupled to `MachOObjectFile`, `MachOObject.h`, load-command unions, dyld opcode accessors, and relocation helpers; `create()` is the read pipeline feeding later layout/writer stages.
- Risks/study notes: many integrity checks are `assert`-only (`n_strx`, relocation section index, relocation count), so malformed input may crash in assertions rather than return structured errors; ARM addend relocation support is explicitly incomplete; linkedit blobs are mostly copied opaquely, so higher-level validation is minimal.
