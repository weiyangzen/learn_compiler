# Research: sources/linux/fs/nls/nls_koi8-r.c

## Purpose
This file implements KOI8-R Russian charset conversion as a single-byte kernel NLS module.

## Important APIs/Data Structures
The file defines `charset2uni[256]`, reverse pages `page00`, `page04`, `page22`, `page23`, and `page25`, `page_uni2charset`, `charset2lower`, `charset2upper`, and the `koi8-r` `nls_table`.

## Control Flow
`uni2char` validates output capacity, selects a reverse Unicode page, and emits a single KOI8-R byte. `char2uni` directly maps a raw byte to Unicode and rejects zero entries. Module init registers `koi8-r`; exit unregisters it.

## Dependencies
The module depends on generated KOI8-R mapping tables, the NLS registry, errno constants, and module macros.

## Integration Points
Filesystems can load the table by `koi8-r`. Box-drawing pages 22, 23, and 25 are included in addition to Cyrillic, reflecting KOI8-R's historical terminal character repertoire.

## Risks
KOI8-R differs from ISO and Windows Cyrillic encodings, so the charset name must match stored bytes. Table-only case conversion may not match Unicode full case folding. Zero byte handling follows the generated callback pattern.

## Test/Build Signals
Tests should cover Russian Cyrillic round trips, box-drawing characters, unmapped Unicode, output capacity errors, and upper/lower table entries.
