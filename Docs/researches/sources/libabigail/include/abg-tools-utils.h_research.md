# Research: sources/libabigail/include/abg-tools-utils.h

Source group: `group-004733-3ab3865ca954`
Grouped report: `Docs/researches/groups/group-004733-3ab3865ca954_research.md`

## `sources/libabigail/include/abg-tools-utils.h`
Purpose: declares shared utility functions and helper types used by libabigail command-line tools and ELF/corpus handling code.

Important symbols/configuration:
- Filesystem/process helpers: `file_exists`, `is_regular_file`, `dir_exists`, `ensure_dir_path_created`, `real_path`, `execute_command_and_get_output`, `find_file_under_dir[s]`, etc.
- Debug-info detection: `file_has_dwarf_debug_info`, `file_has_ctf_debug_info`, `file_has_btf_debug_info`.
- String helpers: prefix/suffix checks, ASCII checks, splitting, trimming, whitespace normalization.
- Suppression generators/loaders: `gen_suppr_spec_from_headers`, `gen_suppr_spec_from_kernel_abi_whitelists`, `load_default_system_suppressions`, `load_default_user_suppressions`.
- Kernel/package helpers: kernel dist path discovery, RPM/DEB naming, kernel package checks.
- Corpus/dependency assembly: `get_dependencies`, `add_binaries_into_corpus_group`, `stick_corpus_and_*_into_corpus_group`, `build_corpus_group_from_kernel_dist_under`.
- `temp_file` wraps `mkstemp` with RAII-like cleanup and stream access.
- `file_type` classifies supported inputs, including ABI XML, ELF, archive/package, directory, tar, and compressed XZ.
- `abidiff_status` is a bitmask exit-status contract used by tools like `abidiff`/`abicompat`.
- `timer` provides elapsed-time measurement and formatting.
- `create_best_elf_based_reader` selects a reader for an ELF file based on debug info and requested origin.
- `xz_decompressor_type` is a custom `std::streambuf` for xz decompression.
- `ABG_ASSERT_NOT_REACHED` aborts with source-location diagnostics.

Dependencies:
- Includes `abg-suppression.h` and `abg-elf-based-reader.h`, so this header bridges utility code with suppression and reader subsystems.
- Uses many IR/container types: `corpus`, `corpus_group`, `environment`, `fe_iface_sptr`, `elf_based_reader_sptr`.

Integration role:
- Acts as a toolbox layer for frontends and CLI tools, especially around input discovery, packaging, decompression, suppression defaults, and corpus construction.
- `abidiff_status` is part of the external behavioral contract of tools.
- `guess_file_type` and decompression support are likely the first stage in tool input pipelines.

Risks:
- Very broad responsibility surface: filesystem, packaging, kernel layouts, decompression, string munging, readers, and status handling all coexist.
- Duplicate declaration of `get_file_path_dirs_under_dir` appears twice; harmless in headers but suggests maintenance drift.
- Custom compression streambufs and temp-file handling are resource-sensitive and require careful implementation.
- Plain enum bitmasks and overloaded operators are easy to misuse if callers assume boolean semantics.

Study notes:
- This header is best read by grouping APIs: file discovery, suppression handling, corpus assembly, packaging/kernel helpers, and generic utilities.
- `file_type` and `abidiff_status` are especially important because they define tool-visible behavior.
- Follow `create_best_elf_based_reader` and corpus-group helpers into implementation to see the actual frontend selection logic.
