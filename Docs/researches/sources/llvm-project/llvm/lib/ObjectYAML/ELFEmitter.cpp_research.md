# Research: sources/llvm-project/llvm/lib/ObjectYAML/ELFEmitter.cpp

Source group: `group-006371-969282a86b5e`
Grouped report: `Docs/researches/groups/group-006371-969282a86b5e_research.md`

## `sources/llvm-project/llvm/lib/ObjectYAML/ELFEmitter.cpp`
- **Purpose:** Main yaml2obj ELF writer. It builds ELF headers, section contents, implicit sections, program headers, and optional DWARF debug sections from YAML.
- **Important symbols/configuration:** `ContiguousBlobAccumulator` for bounded buffered layout; `NameToIdxMap` for section/symbol resolution; template `ELFState<ELFT>` as the core builder; helpers for implicit sections (`initSymtabSectionHeader`, `initStrtabSectionHeader`, `initDWARFSectionHeader`), layout (`initSectionHeaders`, `setProgramHeaderLayout`, `assignSectionAddress`, `alignToOffset`), and per-section writers for relocations, versioning, notes, hashes, BB addr maps, etc.; public entry `yaml2elf`.
- **Dependencies:** Depends on `ELFYAML` schema/types, `DWARFEmitter`/`DWARFYAML` for implicit `.debug_*` generation, ELF type templates from `llvm/Object/ELFTypes.h`, string-table builders, endian writers, and LLVM error/reporting support.
- **Integration role:** This is the top-level ELF materializer for yaml2obj. It merges explicit YAML sections/fills with synthesized sections like `.symtab`, `.strtab`, `.dynsym`, `.dynstr`, `.shstrtab`, and DWARF outputs.
- **Risks:** Layout logic is intentionally permissive to support broken test objects; explicit offsets/sizes can override natural layout and produce inconsistent binaries. Some error handling is deferred via `ContiguousBlobAccumulator`, so failures surface late. Program-header/section-header reordering and exclusion rules are subtle and easy to misuse. Implicit DWARF emission conflicts with explicit raw content by design.
- **Study notes:** `ELFState<ELFT>::writeELF` is the best roadmap. After that, study `initSectionHeaders` for construction order, then the specific `writeSectionContent` overloads relevant to the section kinds you care about.
