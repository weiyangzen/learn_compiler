# Research: sources/gcc/libgfortran/io/format.c

## Purpose
Parses Fortran `FORMAT` strings into a tree of format nodes, caches parsed formats per unit, and supplies traversal/reversion logic for formatted I/O statements.

## Important APIs and Data Structures
- `fnode` and `format_data` from `format.h`.
- Cache helpers: `free_format_hash_table`, `format_hash`, `save_parsed_format`, `find_parsed_format`.
- Parser helpers: `next_char`, `get_fnode`, `format_lex`, `parse_format_list`, `format_error`.
- Traversal helpers: `parse_format`, `next_format0`, `next_format`, `unget_format`, `revert`, `free_format_data`, `free_format`.
- `colon_node`: synthetic node returned during reversion handling.

## Control Flow
`parse_format` optionally looks up a cached parse tree for the current unit, otherwise duplicates the format string and initializes a root parenthesis node plus node arena storage. `format_lex` tokenizes the format string with support for numeric prefixes, strings, hollerith constants, edit-descriptor keywords, and one-token pushback. `parse_format_list` recursively builds a linked tree of `fnode` objects, validates descriptor-specific syntax, records standard conformance diagnostics, and marks whether any data edit descriptors appear. During execution, `next_format` walks the tree through `next_format0`, performs format reversion when data descriptors are exhausted, and can push one node back with `unget_format`.

## Dependencies
- `io.h`, `format.h`, and `<string.h>`.
- Runtime helpers such as `fc_strdup_notrim`, `xmalloc`, `generate_error`, `notify_std`, and compile-option flags for standards and legacy extensions.

## Integration Points
This file is central to formatted I/O. Parsed `fnode` trees are consumed by data-transfer code elsewhere in libgfortran, cached on `gfc_unit`, and reused across repeated statements or loop iterations when possible.

## Risks
- The parser supports many legacy and GNU extensions, which complicates syntax rules and standard diagnostics.
- Cache correctness depends on key ownership and on resetting traversal counters before reuse.
- Reversion semantics are subtle and Fortran-specific; mistakes here can manifest only on long or repeated transfers.
- `FMT_DT` parsing allocates auxiliary descriptor storage inside format nodes, increasing memory-management burden.

## Test/Build Signals
High-value signals include valid/invalid descriptor parsing, legacy missing-comma behavior, zero-width descriptor rules across standards, cache hits vs. fresh parses, `DT` user-defined format parsing, and correct reversion when the format list is exhausted mid-transfer.
