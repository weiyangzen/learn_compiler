# Research: sources/gperf/src/hash-table.cc

## Purpose
`hash-table.cc` implements the duplicate-detection table used while processing keywords. The table stores `KeywordExt*` entries and uses open addressing with double hashing to find equal selected-character signatures quickly.

## Important APIs/Data Structures
The main class is `Hash_Table`, defined in `hash-table.h`.
Important state members are `_table`, `_size`, `_log_size`, `_ignore_length`, and `_collisions`.
The key methods implemented here are the constructor, destructor, `dump()`, `equal()`, and `insert()`.
`size_factor = 10` is a tuning constant used to oversize the table relative to the expected number of entries.

## Control Flow
Construction scales the requested logical size by `size_factor`, rounds up to a power of two using bit-shift logic, allocates the entry vector, and zeroes it.
`insert()` hashes `item->_selchars` with `hashpjw`, computes the initial probe slot and an odd secondary increment, then probes until it finds either an equal existing entry or an empty slot. Equality requires matching `_selchars_length`, identical `_selchars` bytes, and optionally matching `_allchars_length` depending on `_ignore_length`.
`dump()` scans the table to compute display width and then prints collision and content diagnostics.

## Dependencies
The implementation includes `config.h`, `hash-table.h`, `<stdio.h>`, `<string.h>`, `<hash.h>`, and `options.h`. It depends on the `KeywordExt` layout from `keyword.h` and the hashing routine from `lib/hash.cc`.

## Integration Points
This table is part of the keyword-analysis pipeline and is the concrete consumer of the `KeywordExt::_selchars` signatures generated in `keyword.cc`.
The optional `dump()` path integrates with debugging and diagnostics, while `insert()` is the data-plane API used by higher-level search/input logic.

## Risks
The power-of-two sizing plus odd increment guarantee probe coverage, but performance still depends on the quality of the selected-character signatures and the hash function.
The constructor’s size rounding logic assumes the scaled size is nonzero and fits in the chosen integer width.
Memory ownership is external: the table stores raw `KeywordExt*` and never deletes them.

## Test/Build Signals
Duplicate-key detection with and without length sensitivity is the primary behavioral signal.
`_collisions` and `dump()` provide direct runtime visibility into hash quality and table load behavior, which is useful for performance validation.
