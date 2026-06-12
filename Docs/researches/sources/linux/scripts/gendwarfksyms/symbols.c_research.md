# Research: sources/linux/scripts/gendwarfksyms/symbols.c

## Purpose
`symbols.c` manages the exported-symbol set, ELF symbol-address mapping, DWARF DIE associations, pointer fallbacks, and final CRC output for `gendwarfksyms`.

## Important APIs/Data Structures
It maintains two hash tables: `symbol_names` keyed by name and `symbol_addrs` keyed by section/address. Public APIs include `is_symbol_ptr()`, `symbol_read_exports()`, `symbol_read_symtab()`, `symbol_get()`, `symbol_set_ptr()`, `symbol_set_die()`, `symbol_set_crc()`, `symbol_for_each()`, `symbol_print_versions()`, and `symbol_free()`.

## Control Flow
`symbol_read_exports()` reads one symbol name per stdin line and seeds unprocessed symbol records. `symbol_read_symtab()` walks global ELF symbols and records section/address for matching exports. Matching helpers update all symbols with the same name and address. Later DWARF processing sets DIE or pointer DIE addresses, type generation sets CRCs, and `symbol_print_versions()` emits one `#SYMVER` line per symbol.

## Dependencies
The file depends on libelf/GElf, hash helpers, and shared structures from `gendwarfksyms.h`.

## Integration Points
`gendwarfksyms.c` invokes export and symbol-table reads. `dwarf.c` uses symbol lookup and DIE setters. `types.c` iterates symbols to calculate versions and set CRCs.

## Risks
Duplicate names, aliases sharing an address, and missing DWARF require careful state handling. Conflicting CRC assignments produce warnings, not fatal errors. Missing information is warned only at final print time, with a zero/default CRC possible.

## Test/Build Signals
Use objects with aliases, undefined exports, normal global symbols, and `__gendwarfksyms_ptr_` helpers. Expected output should include warnings for missing information and stable CRCs for processed exports.
