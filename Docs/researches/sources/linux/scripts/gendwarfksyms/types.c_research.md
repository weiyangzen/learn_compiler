# Research: sources/linux/scripts/gendwarfksyms/types.c

## Purpose
`types.c` expands DIE fragments into canonical type strings, builds a type map, calculates CRC32 symbol versions, and optionally writes symtypes output.

## Important APIs/Data Structures
Internal structures include `type_list_entry`, `type_expansion`, and `version`. The global `type_map` stores longest expansions for type references. Key functions include `type_map_add()`, `type_map_get()`, `type_parse()`, `type_expand()`, `calculate_version()`, `expand_type()`, `expand_symbol()`, and public `generate_symtypes_and_versions()`.

## Control Flow
`generate_symtypes_and_versions()` initializes recursion tracking, expands all DIE-map entries into `type_map`, expands each exported symbol, calculates CRCs by recursively expanding type references once, optionally records expanded debug strings, writes symtypes if requested, and frees the type map.

## Dependencies
It depends on zlib `crc32`, DIE fragments from `die.c`, symbols from `symbols.c`, kABI type-string overrides from `kabi.c`, and cache helpers.

## Integration Points
This is the final processing phase called from `gendwarfksyms.c` after `dwarf.c` has populated `die_map`. It feeds CRCs back through `symbol_set_crc()` and writes symtypes files requested by `--symtypes`.

## Risks
Unknown type references are fatal during version calculation. The "longest expansion wins" heuristic is central to de-duplicating DIE variants and may need review for new compiler DWARF behavior. Type-string override parsing has strict quote and prefix requirements.

## Test/Build Signals
Run with `--dump-types`, `--dump-versions`, and `--symtypes` to inspect expansions. Regression tests should compare CRCs for recursive types, aliases, kABI type-string overrides, and repeated references.
