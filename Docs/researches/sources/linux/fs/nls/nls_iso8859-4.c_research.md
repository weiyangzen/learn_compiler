# Research: sources/linux/fs/nls/nls_iso8859-4.c

## Purpose
This file implements ISO 8859-4, the older Latin-4 Baltic charset, as a single-byte kernel NLS module.

## Important APIs/Data Structures
It contains `charset2uni`, reverse tables `page00`, `page01`, `page02`, `page_uni2charset`, `charset2lower`, `charset2upper`, and the registered table named `iso8859-4`.

## Control Flow
`uni2char` validates output size and maps Unicode through a page-indexed reverse table. `char2uni` maps a raw byte through `charset2uni`. `init_nls_iso8859_4` registers the table and `exit_nls_iso8859_4` unregisters it.

## Dependencies
The file depends on generated static tables, `register_nls`, `unregister_nls`, module macros, and errno constants.

## Integration Points
It is used by the NLS subsystem for filesystems configured to interpret filenames as ISO 8859-4. Its case maps are made available through the same `nls_table`.

## Risks
ISO 8859-4 is distinct from ISO 8859-13 despite overlapping Baltic use cases; choosing the wrong table changes byte interpretation. Sparse reverse mapping returns `-EINVAL` for unsupported Unicode. No multi-byte or normalization handling exists.

## Test/Build Signals
Signals include successful registration under `iso8859-4`, round-trip conversion of Baltic characters, negative tests for non-repertoire Unicode, and case-fold checks for the charset-specific accented letters.
