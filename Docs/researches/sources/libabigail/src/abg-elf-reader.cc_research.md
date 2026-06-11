# Research: sources/libabigail/src/abg-elf-reader.cc

Source group: `group-004736-c1ed4c7f6add`
Grouped report: `Docs/researches/groups/group-004736-c1ed4c7f6add_research.md`

## `sources/libabigail/src/abg-elf-reader.cc`
- Purpose: implements `abigail::elf::reader`, the main ELF front-end that opens binaries, locates DWARF/CTF/BTF data, lazily loads symbols, gathers ELF properties, and builds a symbol-only `corpus` when no richer debug format is interpreted.
- Important symbols/configuration:
  - `find_alt_dwarf_debug_info_link` parses `.gnu_debugaltlink`.
  - `reader::priv` owns nearly all state: `Elf*`, symbol table section cache, `dt_needed`, debug root paths, formatted debuginfo path string for elfutils, `Dwfl_Callbacks`, `dwfl_sptr`, module/dwarf handles, alternate DWARF/CTF state, `.ctf`/`.BTF` section caches.
  - Lifecycle methods: `initialize_debug_info_root_paths`, `crack_open_elf_file`, `locate_dwarf_debug_info`, `locate_alt_ctf_debug_info`, `locate_ctf_debug_info`, cleanup helpers.
  - Symbol-facing APIs: `symtab()`, `function_symbol_is_exported/undefined`, `variable_symbol_is_exported/undefined`.
  - Corpus-facing APIs: `load_dt_soname_and_needed`, `load_elf_architecture`, `load_elf_properties`, `read_corpus`.
  - File classification helpers at bottom: `elf_file_type`, `get_type_of_elf_file`, and wrapper `get_soname_of_elf_file`.
- Dependencies: elfutils/DWFL, `abg-symtab-reader.h`, suppressions (`abg-suppression-priv.h`), ELF helpers, and `abg-tools-utils.h`.
- Integration role: foundational ELF reader reused directly for symbol-only ABI loading and as the lower layer beneath richer ELF-based readers.
- Risks:
  - `basename(const_cast<char*>(elf_path.c_str()))` mutates/aliases a `std::string` buffer through `const_cast`; that is brittle and libc-dependent.
  - `load_dt_soname_and_needed()` appends to `dt_needed` without clearing it, so repeated property loads on the same initialized reader can duplicate entries.
  - `has_btf_debug_info()` only checks cached `btf_section`; `.BTF` is not discovered during construction, so the method can return false until `find_btf_section()` is called.
  - Alternate DWARF link parsing records `buildid` length but does not visibly validate it against the located file.
  - Kernel-export filtering is applied after symtab lookup, so symbol-table correctness is delegated heavily to `symtab_reader`.
- Study notes: this file is the control plane for ELF ingestion. Follow constructor -> `crack_open_elf_file` -> `locate_*` -> `read_corpus` to understand the read pipeline.
