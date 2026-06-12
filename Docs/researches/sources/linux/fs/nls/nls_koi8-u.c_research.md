# Research: sources/linux/fs/nls/nls_koi8-u.c

## Purpose
This file implements KOI8-U Ukrainian charset conversion as a single-byte kernel NLS module.

## Important APIs/Data Structures
It defines `charset2uni[256]`, reverse pages `page00`, `page04`, `page22`, `page23`, and `page25`, `page_uni2charset`, case maps, and the `nls_table` named `koi8-u`.

## Control Flow
`uni2char` checks output length, uses page-indexed Unicode-to-byte tables, and writes one byte. `char2uni` maps a byte through `charset2uni`. Init registers the NLS table, and exit unregisters it.

## Dependencies
The file depends on NLS registration APIs, errno values, module infrastructure, and generated KOI8-U mapping tables.

## Integration Points
The table is loaded by name for Ukrainian KOI8 filename conversion. It is also a dependency for `nls_koi8-ru.c`, which wraps and modifies this table.

## Risks
KOI8-U differs from KOI8-R in Ukrainian-specific positions, so wrong module selection corrupts those characters. The generated callback rejects zero entries and has no normalization support. Box-drawing and symbol mappings need table accuracy because they share pages with other KOI8 variants.

## Test/Build Signals
Tests should cover Ukrainian-specific Cyrillic characters, shared KOI8-R characters, box-drawing pages, invalid Unicode input, output length errors, and use as the dependency for KOI8-RU.
