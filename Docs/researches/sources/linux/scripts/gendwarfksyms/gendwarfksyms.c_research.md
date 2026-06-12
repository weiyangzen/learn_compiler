# Research: sources/linux/scripts/gendwarfksyms/gendwarfksyms.c

## Purpose
`gendwarfksyms.c` is the main program for the `gendwarfksyms` host utility. It reads exported symbol names, processes ELF/DWARF input files, and prints symbol version records.

## Important APIs/Data Structures
Global option flags include `debug`, `dump_dies`, `dump_die_map`, `dump_types`, `dump_versions`, `stable`, and `symtypes`. Key functions are `usage()`, `process_module()`, and `main()`. It uses elfutils `Dwfl_Callbacks` for offline section addresses and debug-info lookup.

## Control Flow
`main()` parses options, reads exported symbols from stdin, optionally opens a symtypes output file, and for each input ELF opens the file, reads symbol-table addresses and kABI rules, reports it to DWFL, processes modules/CUs through `process_module()`, then frees per-file kABI state. After all inputs, it closes symtypes output, prints `#SYMVER` lines, and frees symbols.

## Dependencies
The file depends on libc, `getopt_long`, file descriptors, elfutils libdwfl, and internal modules declared in `gendwarfksyms.h`.

## Integration Points
It orchestrates `symbols.c`, `kabi.c`, `dwarf.c`, `die.c`, and `types.c`. The Makefile links it with `-ldw -lelf -lz`.

## Risks
Missing debug info is fatal during DWARF unit processing. Exported-symbol input must be well-formed. State is global across input files for symbols, while DIE and kABI maps are cleared per processed module/object, so lifecycle ordering is important.

## Test/Build Signals
Run `gendwarfksyms [options] elf-object-file ... < symbol-list` and check for deterministic `#SYMVER <symbol> 0x<crc>` output. Option-specific tests should exercise `--stable`, `--symtypes`, and dump flags.
