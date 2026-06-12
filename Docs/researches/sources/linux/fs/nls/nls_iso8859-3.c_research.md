# Research: sources/linux/fs/nls/nls_iso8859-3.c

## Purpose
This file implements ISO 8859-3, Latin-3, covering Esperanto, Galician, Maltese, and Turkish-era mappings. It supplies single-byte NLS conversion and case maps.

## Important APIs/Data Structures
The main structures are `charset2uni[256]`, reverse pages `page00`, `page01`, `page02`, `page_uni2charset`, `charset2lower`, `charset2upper`, and an `nls_table` for `iso8859-3`.

## Control Flow
The callbacks use a direct table path. `uni2char` checks `boundlen`, looks up a reverse page by Unicode high byte, and writes one byte. `char2uni` maps one input byte through `charset2uni` and returns an error for zero. Init/exit manage NLS registration.

## Dependencies
Dependencies are limited to kernel module support, `linux/nls.h`, errno definitions, and generated mapping tables.

## Integration Points
Filesystem code can load this charset by name and use its conversion callbacks and byte case maps for filenames stored in ISO 8859-3.

## Risks
The charset has obsolete and sparse assignments, so table accuracy is the primary risk. It has no support for Turkish characters outside the ISO 8859-3 repertoire or for Unicode normalization. `char2uni` assumes one byte is available.

## Test/Build Signals
Tests should confirm module registration, round trips for distinctive Latin-3 letters, failure for unmapped Unicode, output capacity handling, and case map consistency.
