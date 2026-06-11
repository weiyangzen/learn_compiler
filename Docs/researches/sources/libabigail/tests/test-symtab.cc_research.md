# Research: sources/libabigail/tests/test-symtab.cc

Source group: `group-004748-cd8f370e961b`
Grouped report: `Docs/researches/groups/group-004748-cd8f370e961b_research.md`

## `sources/libabigail/tests/test-symtab.cc`
- Purpose: Catch-based unit/integration tests for corpus symbol tables, alias handling, kernel exports, CRCs, and whitelist-generated suppressions.
- Important symbols/config: `read_corpus()` always creates a DWARF reader with `load_all_type=true` and `linux_kernel_mode=true`, optionally adds suppressions generated from whitelist files, and returns `fe_iface::status`. `assert_symbol_count()` centralizes expectations for exported and undefined function/variable symbol maps. Test cases cover empty/no-debug binaries, simple exports/imports, whitelist filtering, aliases, kernel module exports across several versions, and CRC-bearing kernel symtabs.
- Dependencies/integration/risks/study notes: depends on `abg-corpus`, `abg-dwarf-reader`, whitelist generation, and Catch. There is a visible bug in `assert_symbol_count()`: the condition blocks for undefined functions/variables are swapped, so the helper is brittle when only one undefined-symbol count is meant to be asserted.
