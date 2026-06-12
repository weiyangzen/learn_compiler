# Research: sources/linux/scripts/mod/symsearch.c

## Purpose
`symsearch.c` builds a searchable table for finding the nearest valid ELF symbol to a relocation/address.

## Important APIs/Data Structures
The public APIs are `symsearch_init()`, `symsearch_finish()`, and `symsearch_find_nearest()`. Internal `struct syminfo` stores symbol index, section index, and address; `struct symsearch` owns a sorted flexible array.

## Control Flow
Initialization counts valid symbols, allocates a table, populates section/address/index records, masks ARM Thumb bit zero for function symbols, sorts records, and coalesces duplicate section/address entries to a stable first symbol. Lookup performs binary search around a target section/address and returns the closest symbol within `min_distance`.

## Dependencies
It depends on `modpost.h`, `qsort`, `xalloc`, ELF symbol metadata, and `is_valid_name()`.

## Integration Points
`modpost.c` uses nearest-symbol lookup when reporting section mismatch diagnostics and relocation context.

## Risks
The table assumes the mapped ELF does not change between count and populate. Duplicate symbols are tolerated but intentionally collapsed for deterministic lookup.

## Test/Build Signals
Expected signals are deterministic section mismatch reports that name sensible nearby symbols, plus clean build of `symsearch.o`.
