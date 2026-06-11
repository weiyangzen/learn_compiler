# Research: sources/llvm-project/llvm/lib/ObjectYAML/MachOEmitter.cpp

Source group: `group-006372-c4fa48a38531`
Grouped report: `Docs/researches/groups/group-006372-c4fa48a38531_research.md`

## `sources/llvm-project/llvm/lib/ObjectYAML/MachOEmitter.cpp`
- Purpose: Mach-O and fat Mach-O emitter; serializes headers, load commands, section contents, relocations, `__LINKEDIT` payloads, and universal binary slices.
- Important symbols/configuration: `MachOWriter` drives normal Mach-O emission (`writeHeader`, `writeLoadCommands`, `writeSectionData`, `writeRelocations`, `writeLinkEditData`); templated `writeLoadCommandData<>` specializes payload handling for segment/dylib/rpath/build-version commands; `UniversalWriter` handles fat headers/arches and per-slice emission.
- Dependencies/integration/risk notes: depends on `MachO.def`, DWARF emitter hooks, endian swapping, dyld opcode/trie encoders, and `YamlObjectFile`; risks are offset/cmdsize consistency, linkedit ordering by `dataoff`, section-content conflicts with `DWARF`, and architecture/endian-sensitive relocation packing.
