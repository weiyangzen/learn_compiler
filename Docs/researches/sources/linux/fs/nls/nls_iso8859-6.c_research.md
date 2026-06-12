# Research: sources/linux/fs/nls/nls_iso8859-6.c

## Purpose
This file implements ISO 8859-6 Arabic as a single-byte NLS table for kernel filename conversion.

## Important APIs/Data Structures
The file defines `charset2uni[256]`, reverse pages `page00` and `page06`, `page_uni2charset`, byte case maps, and an `nls_table` named `iso8859-6`.

## Control Flow
`uni2char` performs a page-indexed reverse lookup and emits one byte. `char2uni` performs a direct byte lookup. Init registers the table and exit unregisters it.

## Dependencies
Dependencies are kernel NLS APIs, errno definitions, module macros, and generated Arabic mapping tables.

## Integration Points
The module is reached through `load_nls("iso8859-6")`. It exposes case maps even though Arabic itself has no upper/lower case; ASCII entries still matter for mixed filenames.

## Risks
ISO 8859-6 is a basic Arabic charset and does not encode shaping, presentation forms, or normalization. The callback rejects zero table entries and unsupported Unicode pages. Callers must supply at least one input byte to `char2uni`.

## Test/Build Signals
Build should register `iso8859-6`. Runtime tests should round-trip Arabic letters from page 06, ASCII, unmappable Arabic presentation forms, zero output length, and ASCII case map entries.
