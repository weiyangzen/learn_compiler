# Research: sources/linux/fs/nls/nls_iso8859-2.c

## Purpose
This file implements ISO 8859-2, Latin-2 for Slavic and Central European languages, as a kernel NLS table.

## Important APIs/Data Structures
It defines `charset2uni[256]`, reverse pages `page00`, `page01`, and `page02`, `page_uni2charset[256]`, `charset2lower`, `charset2upper`, and an `nls_table` named `iso8859-2`.

## Control Flow
`uni2char` splits the Unicode value into page and offset, finds the page-specific reverse table, and emits a single byte when present. `char2uni` performs direct table lookup from byte to Unicode and rejects zero mappings. Module init and exit only register and unregister the table.

## Dependencies
This module depends on the generated table data, NLS registration APIs, module macros, and errno definitions.

## Integration Points
The file integrates through `load_nls("iso8859-2")` and supplies case maps through `struct nls_table` for filename handling in Central European encodings.

## Risks
Characters are limited to the static ISO 8859-2 repertoire; Unicode characters outside pages 00, 01, or 02 return `-EINVAL`. Case folding must be validated for accented letters because lookup correctness can depend on it. As with the generated pattern, byte zero is not converted through `char2uni`.

## Test/Build Signals
Build should register `iso8859-2`. Tests should cover Central European letters from pages 01/02, ASCII compatibility, unmappable Unicode, zero output buffer behavior, and case table mappings for accented upper/lower pairs.
