# Research: sources/linux/fs/nls/nls_cp866.c

## Purpose
This file implements the Linux NLS table for code page 866, described as Cyrillic/Russian. It provides byte-to-Unicode conversion, exact Unicode-to-CP866 conversion, and CP866 byte case maps for filesystem filename handling.

## Important APIs/Data Structures
- `charset2uni[256]` maps CP866 bytes to Unicode, including ASCII, Cyrillic letters, symbols, and box-drawing characters.
- Reverse lookup pages `page00`, `page04`, `page21`, `page22`, and `page25` cover Latin/control, Cyrillic, symbol, mathematical, and box-drawing Unicode ranges.
- `page_uni2charset[256]` maps Unicode high bytes to the reverse page tables.
- `charset2lower[256]` and `charset2upper[256]` encode ASCII and Cyrillic byte case pairs.
- `table` registers charset `"cp866"` with `uni2char()` and `char2uni()`.

## Control Flow
`init_nls_cp866()` registers the table during module initialization. `uni2char()` validates output capacity, chooses a reverse page from the Unicode high byte, and emits the CP866 byte for a nonzero exact mapping. It returns `-ENAMETOOLONG` for insufficient output capacity and `-EINVAL` for unsupported Unicode.

`char2uni()` converts a single raw byte through `charset2uni`, treating a zero Unicode result as invalid. `exit_nls_cp866()` unregisters the table.

## Dependencies
The module uses Linux module macros, the NLS API, and errno constants. The generated comments indicate the Unicode-to-charset table contains only exact mappings.

## Integration Points
The registered `cp866` NLS table is consumed by filesystems that need Russian/Cyrillic DOS filename encoding. The case maps are part of the integration for case-insensitive lookup. Module metadata identifies it as `NLS Codepage 866 (Cyrillic/Russian)`.

## Risks
CP866 is not interchangeable with CP855 even though both are Cyrillic; byte positions and case-pair tables differ. Unicode Cyrillic letters outside the CP866 repertoire fail reverse conversion. The zero sentinel makes Unicode NUL invalid and represents table holes. `char2uni()` assumes the caller supplied at least one byte.

## Test/Build Signals
Build signals include the `cp866` table initializer and module metadata. Runtime tests should verify Russian Cyrillic upper/lower round trips, ASCII identity, box-drawing mappings, unsupported Unicode failure, `-ENAMETOOLONG` for no output space, and correct NLS registration/unregistration.
