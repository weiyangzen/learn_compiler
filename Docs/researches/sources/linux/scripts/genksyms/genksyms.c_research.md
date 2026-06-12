# Research: sources/linux/scripts/genksyms/genksyms.c

## Purpose
This is the main implementation of `genksyms`, the host tool that records parsed C symbol definitions, expands referenced types, and emits stable CRCs for exported symbols used by kernel module versioning.

## Important APIs/Data Structures
The symbol table is `symbol_hashtable`, a script-local hashtable keyed by CRC32 of symbol names. Public APIs used by the parser are `find_symbol()`, `add_symbol()`, `export_symbol()`, list allocation/copy/free helpers, and `error_with_pos()`. `struct symbol` tracks name, namespace, definition token list, declaration/reference state, extern state, override state, expansion trail, and modification status.

## Control Flow
`main()` parses debug, warning, reference, dump, and preserve options, reads optional reference definitions, then calls `yyparse()`. Parser callbacks add definitions into the hashtable. `export_symbol()` looks up an exported normal symbol, recursively expands its definition through typedefs, enum constants, structs, unions, and enums, computes a CRC32 over the expanded token stream, reports reference-version changes, and prints `#SYMVER name crc`.

## Dependencies
It depends on `genksyms.h`, generated yacc/flex functions, script hashtable/list helpers, libc allocation and getopt, and the token-list shape created by `parse.y` and `lex.l`.

## Integration Points
`parse.y` calls `add_symbol()` and `export_symbol()`. `lex.l` calls `find_symbol()` to classify typedefs and enum constants. Kbuild consumes the emitted `#SYMVER` lines and optional dumped type files.

## Risks
Bad reference files can trigger undefined-symbol expansion hazards. Recursive type expansion relies on `expansion_trail` bookkeeping. Anonymous enum counter state is global. Preserve/reference behavior can convert ABI changes into errors.

## Test/Build Signals
Signals include module builds generating stable CRCs, `-T` type dumps, `-r` reference comparisons, debug occupancy output, and nonzero exit when warnings/errors are enabled and ABI definitions changed.
