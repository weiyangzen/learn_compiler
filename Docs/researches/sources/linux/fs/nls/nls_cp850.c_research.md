# Research: sources/linux/fs/nls/nls_cp850.c

## Purpose
This file implements the Linux NLS module for code page 850, described as a European DOS charset. It supplies byte-to-Unicode and exact Unicode-to-byte translation for CP850 filenames plus byte case-folding tables used by filesystem name handling.

## Important APIs/Data Structures
- `charset2uni[256]` maps CP850 bytes to Unicode, covering ASCII, Western European Latin characters, currency and punctuation, and box-drawing symbols.
- Reverse lookup pages `page00`, `page01`, `page20`, and `page25` cover the Unicode pages needed for CP850 exact reverse conversion.
- `page_uni2charset[256]` dispatches reverse conversion by Unicode high byte and marks unsupported pages as `NULL`.
- `charset2lower[256]` and `charset2upper[256]` map CP850 bytes to lowercase or uppercase equivalents, including extended Latin pairs.
- `uni2char()`, `char2uni()`, `table`, `init_nls_cp850()`, and `exit_nls_cp850()` form the NLS module interface.

## Control Flow
On module initialization, `init_nls_cp850()` registers the `table` with charset name `"cp850"`. `uni2char()` first checks `boundlen`; with no output space it returns `-ENAMETOOLONG`. It then uses the Unicode high byte to select a reverse page and the low byte to select the CP850 byte. If the slot is nonzero, one byte is written and length 1 is returned; otherwise conversion fails with `-EINVAL`.

`char2uni()` converts one raw byte through `charset2uni` and rejects a zero Unicode result with `-EINVAL`. Module exit unregisters the table.

## Dependencies
The implementation includes kernel module headers, string/kernel support headers, the Linux NLS API, and errno definitions. The table comment states that Unicode-to-charset mappings are exact only.

## Integration Points
The registered charset name `cp850` is the integration point for filesystem mount options and NLS lookup. Filesystems that need Western European DOS name conversion can call the callbacks indirectly through the NLS layer. The module metadata names it `NLS Codepage 850 (Europe)`.

## Risks
CP850 is close to, but not identical with, other Western DOS codepages; using the wrong module can corrupt high-byte filenames while ASCII still appears correct. Reverse conversion rejects characters that lack exact byte mappings. The zero sentinel blocks Unicode NUL conversion and marks unmapped slots. Case maps are byte maps, not full Unicode case folding.

## Test/Build Signals
Build signals are successful compilation of the table initializer and module macros. Runtime tests should validate Western European accented letters, ASCII identity mappings, selected box-drawing entries, `charset2upper`/`charset2lower` behavior, failure for unsupported Unicode pages, `-ENAMETOOLONG` for empty output buffers, and registration under `cp850`.
