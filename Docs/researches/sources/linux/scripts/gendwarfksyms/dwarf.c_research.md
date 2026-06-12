# Research: sources/linux/scripts/gendwarfksyms/dwarf.c

## Purpose
`dwarf.c` walks DWARF compilation units, identifies exported symbols, converts their type DIEs into normalized type strings, and applies stable kABI rules while populating the DIE map.

## Important APIs/Data Structures
Important state includes `struct state`, `struct expansion_state`, and `struct kabi_state`. Core functions include `process_cu()`, `process_die_container()`, `process_type()`, many `process_*_type()` handlers, `resolve_fqns()`, `process_exported_symbols()`, `process_symbol_ptr()`, and kABI helpers for reserved/ignored/renamed members.

## Control Flow
`process_cu()` first resolves fully qualified names, then walks the CU for exported subprograms and variables, then processes saved symbol-pointer fallbacks. `process_type()` checks expansion caches, chooses complete or unexpanded DIE states, dispatches on DWARF tag, and appends fragments to parent caches. Structure, union, enum, array, subroutine, member, and modifier handlers emit normalized strings and selected attributes.

## Dependencies
The file depends on elfutils libdw, shared `gendwarfksyms` maps, symbol lookup, kABI rule queries from `kabi.c`, and cache helpers. It uses DWARF tags and attributes such as `DW_AT_type`, `DW_AT_name`, `DW_AT_linkage_name`, `DW_AT_byte_size`, and `DW_AT_decl_file`.

## Integration Points
`gendwarfksyms.c` calls `process_cu()` for every DWARF CU. `symbols.c` supplies the exported-symbol set, `die.c` stores expansions, `kabi.c` supplies stability overrides, and `types.c` consumes the resulting map to calculate CRCs.

## Risks
DWARF producer differences are a major risk, especially omitted external symbols, abstract origins, Rust linkage names, private `.c` definitions, and missing type attributes. Stable kABI behavior intentionally hides some changes, so malformed rules can preserve ABI versions incorrectly.

## Test/Build Signals
Use `gendwarfksyms --dump-dies`, `--dump-die-map`, `--dump-types`, and `--dump-versions` on representative C/Rust objects. Compare symbol CRCs before/after controlled ABI changes and kABI reserved/ignored/override examples.
