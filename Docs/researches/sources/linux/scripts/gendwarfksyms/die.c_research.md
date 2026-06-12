# Research: sources/linux/scripts/gendwarfksyms/die.c

## Purpose
`die.c` manages `gendwarfksyms`' cache of DWARF DIE expansions, keyed by DIE address and processing state.

## Important APIs/Data Structures
It defines a global `die_map` hash table and counters for hits/misses. Public functions include `die_map_get()`, `__die_map_get()`, `die_map_for_each()`, `die_map_free()`, `die_map_add_string()`, `die_map_add_linebreak()`, and `die_map_add_die()`. `struct die` and `struct die_fragment` are declared in `gendwarfksyms.h`.

## Control Flow
`die_map_get()` returns an existing entry for a DIE/state or creates a new incomplete one. Processing code appends string, linebreak, and child-DIE fragments as it formats types. `die_map_free()` walks all entries, frees fragment-owned strings and FQNs, reports optional debug stats, and clears the hash table.

## Dependencies
It depends on libdw DIE addresses, kernel-style hash/list helpers, and allocation wrappers via `gendwarfksyms.h`.

## Integration Points
`dwarf.c` populates the map while walking DWARF. `types.c` later reads it to build type expansions and symbol CRCs.

## Risks
Correctness depends on stable DIE addresses within a processed DWARF object. Fragment references store child DIE addresses, so missing cache states later become fatal expansion errors. The map is global and must be freed between modules.

## Test/Build Signals
Debug runs with `--dump-die-map` report hit/miss and state counts. Functional validation is that repeated type references reuse cached expansions and generated symbol versions remain deterministic.
