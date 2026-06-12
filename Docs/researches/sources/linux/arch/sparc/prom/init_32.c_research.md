# Research: sources/linux/arch/sparc/prom/init_32.c

## Purpose
Initializes the SPARC32 PROM library from the ROM vector, identifies firmware version details, and seeds root-node, memory, and ranges state.

## Important APIs/Data Structures
- Main entry point: `prom_init()`.
- Important globals: `romvec`, `prom_vers`, `prom_rev`, `prom_prev`, `prom_root_node`, and `prom_nodeops`.

## Control Flow
- `prom_init()` stores the ROM vector, classifies the PROM version, records revision values and node-operation pointers, resolves the root node, validates key pointers, then calls `prom_meminit()` and `prom_ranges_init()` before printing a version banner.

## Dependencies
- Depends on firmware-provided `linux_romvec` structures and the PROM helper routines defined elsewhere in the library.

## Integration Points
- This is the early SPARC32 PROM bootstrap point that must run before any other PROM helper is used.

## Risks
- It treats malformed ROM vectors as fatal, so any mismatch in early firmware ABI handling halts the machine before broader diagnostics are available.

## Test/Build Signals
- Runtime signal is the PROM version banner and successfully initialized root node and memory-bank state.
