# Research: sources/llvm-project/llvm/include/llvm/ObjectYAML/MachOYAML.h

Source group: `group-006226-e05f9e594f56`
Grouped report: `Docs/researches/groups/group-006226-e05f9e594f56_research.md`

## `sources/llvm-project/llvm/include/llvm/ObjectYAML/MachOYAML.h`
Purpose: declares the YAML-side object model for Mach-O single-arch and universal binaries. Important symbols: structs for relocations, sections, `LoadCommand`, symbol table entries, dyld link-edit opcode streams (`RebaseOpcode`, `BindOpcode`), export trie, `LinkEditData`, `Object`, `FatHeader`, `FatArch`, and `UniversalBinary`; extensive `MappingTraits`/`ScalarEnumerationTraits`; `char_16` and `uuid_t` scalar adapters; load-command mapping generation via `MachO.def`. Dependencies: `llvm/BinaryFormat/MachO.h`, DWARF YAML, generic YAML traits, and generated enum/load-command tables. Integration role: this is the declarative bridge from YAML into complex Mach-O load-command/linkedit structures, including raw payload escape hatches. Risks/study notes: `LoadCommand` is highly polymorphic but represented structurally with generic `Data` plus auxiliary vectors/bytes; unions are avoided here, but validation is required because some fields only make sense for specific command types.
