# Research: sources/linux/scripts/kallsyms.c

## Purpose
This host utility reads a linker map, filters and sorts kernel symbols, compresses symbol names, and emits assembler source defining the runtime kallsyms lookup tables.

## Important APIs/Data Structures
`struct sym_entry` stores address, compressed length, original sequence, and symbol bytes with type prefix. `struct addr_range` tracks text and inittext bounds. Global arrays `table`, `token_profit`, `best_table`, and `best_table_len` hold symbols and compression state.

## Control Flow
`main()` parses `--all-symbols` and `--pc-relative`, reads map entries, drops ignored symbols, shrinks to valid ranges unless all symbols are requested, sorts by address with tie-breakers, optimizes a byte-pair token table, compresses symbol names, then emits assembler labels for counts, names, markers, token table/index, offsets, and name-order sequences.

## Dependencies
It depends on libc, getopt, `xalloc.h`, and linker map format `addr type name`. It expects range markers such as `_stext`, `_etext`, `_sinittext`, `_einittext`, and `_text`.

## Integration Points
Kbuild runs it while creating kallsyms assembly during kernel linking. The generated labels are consumed by kernel kallsyms runtime code.

## Risks
Symbol length is capped by `KSYM_NAME_LEN`. PC-relative offsets must fit in signed 32 bits. Filtering depends on text range marker stability across link passes. Compression mutates symbol buffers in place before later expansion for comments.

## Test/Build Signals
Signals are valid generated assembly, stable kallsyms link passes, no line-format or symbol-length errors, and no relative offset range failures.
