# Research: sources/libabigail/src/abg-elf-helpers.h

Source group: `group-004736-c1ed4c7f6add`
Grouped report: `Docs/researches/groups/group-004736-c1ed4c7f6add_research.md`

## `sources/libabigail/src/abg-elf-helpers.h`
- Purpose: public declaration surface for the ELF helper layer implemented in `abg-elf-helpers.cc`.
- Important symbols/configuration:
  - `dwfl_deleter` and `dwfl_sptr` wrap elfutils `Dwfl*` with RAII semantics.
  - ABI-facing typedefs: `addr_elf_symbol_sptr_map_type`, `address_set_type`, `address_set_sptr`.
  - Declares all helper families: value conversion, section lookup, symbol versioning, architecture detection, kernel detection, DWFL helpers, dynamic tag lookup, and SONAME lookup.
  - Defines `hash_table_kind` used to classify SYSV vs GNU hash sections.
- Dependencies: includes `config.h`, elfutils headers, `gelf.h`, `abg-ir.h`. This means ELF helpers are directly coupled to IR symbol abstractions.
- Integration role: stable interface layer between ELF utility code and reader/symtab consumers.
- Risks: the header exports a large mixed-responsibility API surface; callers need to understand which helpers are pure queries versus ones that rely on ELF file type or symbol-table conventions.
- Study notes: read this first to understand helper categories, then the `.cc` file for behavior details.
