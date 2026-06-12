# Research: sources/linux/fs/nls/nls_iso8859-9.c

## Purpose
This file implements ISO 8859-9, Latin-5 Turkish, as a kernel NLS single-byte charset table.

## Important APIs/Data Structures
Key data includes `charset2uni[256]`, reverse pages `page00` and `page01`, `page_uni2charset`, `charset2lower`, `charset2upper`, and an `nls_table` registered as `iso8859-9`.

## Control Flow
`uni2char` maps Unicode through the reverse table after a buffer-length check. `char2uni` maps an input byte directly. Init and exit wrap `register_nls` and `unregister_nls`.

## Dependencies
This file depends on `linux/nls.h`, module init/exit support, errno constants, and generated table data.

## Integration Points
It integrates with filesystems through `load_nls("iso8859-9")` and provides Turkish-aware case maps for byte-level filename folding.

## Risks
Turkish dotted/dotless I handling is table-driven and locale-sensitive in user expectations; this module only implements the fixed charset tables. It rejects unmapped Unicode values and does not normalize decomposed forms. Using ISO 8859-1 instead would mis-handle the Turkish-specific byte positions.

## Test/Build Signals
Tests should cover Turkish-specific letters, ASCII compatibility, unmapped Unicode, output-bound failure, and case maps for dotted/dotless I-related bytes.
