# Research: sources/libabigail/include/abg-elf-reader.h

Source group: `group-004732-9d30ba02a72a`
Grouped report: `Docs/researches/groups/group-004732-9d30ba02a72a_research.md`

## `sources/libabigail/include/abg-elf-reader.h`
- Purpose: declares the generic ELF frontend that opens ELF files, exposes symbol/debug sections, and can build a symbol-only `corpus`.
- Important symbols:
  - `enum elf_type`
  - `class elf::reader : public fe_iface`
  - ELF/DWARF/CTF/BTF probes: `has_dwarf_debug_info`, `find_ctf_section`, `find_btf_section`, `refers_to_alt_debug_info`.
  - Symbol queries: `function_symbol_is_exported`, `variable_symbol_is_exported`, undefined-symbol lookups.
  - Metadata loaders: `load_dt_soname_and_needed`, `load_elf_architecture`, `load_elf_properties`.
  - Utility functions: `get_soname_of_elf_file`, `get_type_of_elf_file`.
- Dependencies: `libdwfl`, `abg-fe-iface.h`, `abg-ir.h`, `abg-suppression.h`.
- Integration role: lowest ELF-aware frontend; provides file handles, symbol table access, and shared plumbing reused by higher readers.
- Risks:
  - Large surface area mixes file-format probing, symbol lookup, and corpus construction in one interface.
  - Returns raw `Elf*`, `Dwarf*`, `Elf_Scn*`; lifetime/ownership is implicit.
- Study notes: read this before `abg-dwarf-reader.h`; it defines the common ELF capabilities DWARF readers extend.
