# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-debug-names-ftu-ltu-mix-helper1.s

## Purpose
This is the second local type-unit/debug-names helper. It mirrors the `AMono` fixture with `struct BMono { int x; };` and `globalMono1`, giving mixed FTU/LTU tests another independently signed type unit and name index.

## Important APIs/data structures
The data symbol is `globalMono1`. The DWARF data includes a COMDAT type unit with signature `5884764266900841573`, a compile unit for `helper1.cpp`, a variable DIE for `globalMono1`, a declaration DIE for `BMono` using `DW_AT_signature`, `.debug_addr`, and a `.debug_names` table indexing `int`, `BMono`, and `globalMono1`.

## Control flow
There is no function code. The object contributes one global BSS object and debug metadata.

## Dependencies
The file depends on DWARF v5 type-unit and `.debug_names` support, including `DW_IDX_type_unit`, `DW_IDX_die_offset`, and parent entries. It is designed to be combined with other debug-names fixtures in the same test link.

## Integration points
BOLT's debug-name preservation or regeneration must keep this unit separate from the `AMono` unit while maintaining correct local type-unit references. It also tests that multiple `.debug_names` contributions can coexist without bucket or unit-list corruption.

## Risks
The fixture is structurally similar to the `AMono` helper, so accidental deduplication by name or type shape would be wrong. Changing `globalMono1` to share names with another file would reduce the coverage of distinct name-index entries.

## Test/build signals
Expected signals are successful assembly, `globalMono1` in the symbol table, and decoded `.debug_names` after BOLT retaining three entries with valid DIE offsets and type-unit index references.
