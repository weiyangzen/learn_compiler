# Research: sources/libabigail/src/abg-elf-helpers.cc

Source group: `group-004736-c1ed4c7f6add`
Grouped report: `Docs/researches/groups/group-004736-c1ed4c7f6add_research.md`

## `sources/libabigail/src/abg-elf-helpers.cc`
- Purpose: central ELF utility implementation for section lookup, symbol metadata conversion, symbol versioning, architecture checks, Linux-kernel-specific helpers, DWFL setup, dynamic tag lookup, and SONAME extraction.
- Important symbols/configuration:
  - Enum/value converters: `stt_to_elf_symbol_type`, `stb_to_elf_symbol_binding`, `stv_to_elf_symbol_visibility`, `e_machine_to_string`.
  - Section helpers: `find_section*`, `find_symbol_table_section`, `find_hash_table_section_index`, `.text/.bss/.rodata/.data/.opd` finders.
  - Versioning: `get_symbol_versionning_sections`, `get_version_*_for_versym`, `get_version_for_symbol`.
  - Kernel helpers: `find_ksymtab*`, `is_linux_kernel_module`, `is_linux_kernel`, `get_crc_for_symbol`.
  - Arch/binary helpers: `architecture_is_*`, `architecture_is_big_endian`, `lookup_ppc64_elf_fn_entry_point_address`, `get_binary_load_address`, `get_architecture_word_size`, `is_executable`, `is_dso`, `maybe_adjust_et_rel_sym_addr_to_abs_addr`.
  - Dynamic/DWFL helpers: `lookup_data_tag_from_dynamic_segment`, `initialize_dwfl_callbacks`, `create_new_dwfl_handle`, `get_soname_of_elf_file`.
  - Feature macros gate architecture support: `HAVE_EM_AARCH64_MACRO`, `HAVE_EM_TILEPRO_MACRO`, `HAVE_EM_TILEGX_MACRO`, `HAVE_EM_RISCV_MACRO`.
- Dependencies: heavy use of elfutils (`libdwfl`, `gelf`, `Elf_*`, `GElf_*`) plus `abg-tools-utils.h` and `abg-ir.h` for `elf_symbol` types.
- Integration role: shared low-level substrate used by ELF readers and symbol-table readers. This file concentrates ABI/binary-format knowledge that higher layers reuse.
- Risks:
  - Several converters abort on unexpected enum values via `ABG_ASSERT_NOT_REACHED`; newer ELF constants can become hard failures instead of soft fallbacks.
  - Many helpers assume successful `gelf_*`/`elf_*` calls and dereference results with limited null checking.
  - `get_crc_for_symbol` reads raw bytes with `reinterpret_cast<uint32_t*>` and does not visibly account for target endianness.
  - `get_version_needed_for_versym` traversal logic is subtle and easy to get wrong; it mutates `verneed` inside the inner loop rather than advancing `vernaux`.
  - `get_soname_of_elf_file` has early returns before `elf_end`/`close`, so failure paths can leak resources.
- Study notes: this file is the best single map of libabigail’s ELF assumptions, especially around symbol tables, GNU versioning, PPC64 `.opd`, and Linux kernel export conventions.
