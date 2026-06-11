# Research: sources/libabigail/src/abg-symtab-reader.cc

Source group: `group-004740-73757cab160a`
Grouped report: `Docs/researches/groups/group-004740-73757cab160a_research.md`

## `sources/libabigail/src/abg-symtab-reader.cc`
Purpose: implements `abigail::symtab_reader::symtab` loading and query logic for ELF symbol tables, plus `symtab_filter::matches`. It builds name/address lookup tables, tracks undefined/public/kernel-exported symbols, and normalizes architecture-specific symbol addresses.

Important symbols/configuration: `symtab::load/load_`, `lookup_symbol`, `function_symbol_is_exported`, `variable_symbol_is_undefined`, `update_main_symbol`, `setup_symbol_lookup_tables`, `update_function_entry_address_symbol_map`, `add_alternative_address_lookups`, and `collect_undefined_fns_and_vars_linkage_names`. Linux-kernel-specific handling recognizes `__ksymtab_*`, `__crc_*`, and `__kstrtabns_*`; PPC entry-address lookup, ARM32 thumb-bit clearing, ARM64 top-byte/tag canonicalization, and `.cfi` alternate lookups are all explicitly encoded.

Dependencies: heavily depends on `abg-elf-helpers.h` for ELF classification/address adjustment/version/CRC helpers, `abg-ir.h` types via `elf_symbol`, libelf/GElf APIs, and `filtered_symtab` from the header. It also consumes a suppression predicate so callers can exclude symbols from the public iteration set without removing them from lookup maps.

Integration role: this is the main bridge from raw ELF `.symtab` data into libabigail’s internal `elf_symbol` model. Other readers can then query exported/undefined symbols deterministically via sorted `symbols_`, name maps, and address maps.

Risks: behavior relies on many `ABG_ASSERT`s for invariants like unique kernel metadata and valid section offsets, so malformed or unexpected binaries may abort in assert-enabled builds. Suppressed symbols remain discoverable through lookup maps, which is intentional but easy to misuse. `lookup_undefined_variable_symbol` is slower than the function version because it re-filters the whole symtab instead of using `undefined_var_symbols_`.

Study notes: follow the load flow in order: raw ELF scan, kernel metadata collection, `elf_symbol::create`, alias/address-table construction, suppression pass, alternate-address pass, then post-processing for ksymtab/CRC/namespace decoration. The PPC and kernel branches are the main ABI-sensitive logic.
