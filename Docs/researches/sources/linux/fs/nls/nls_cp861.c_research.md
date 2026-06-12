# Research: sources/linux/fs/nls/nls_cp861.c

## Purpose
This file implements the Linux NLS table for code page 861, an Icelandic DOS charset. It translates legacy CP861 bytes to Unicode, translates exact Unicode code points back to CP861 bytes, and supplies case-folding tables for filesystem name operations.

## Important APIs/Data Structures
- `charset2uni[256]` is the byte-to-Unicode map, with ASCII, Icelandic/Latin letters, Greek or symbol entries, math symbols, and box-drawing characters.
- Reverse lookup pages `page00`, `page01`, `page03`, `page20`, `page22`, `page23`, and `page25` represent the Unicode pages that CP861 can encode.
- `page_uni2charset[256]` dispatches reverse conversion by Unicode high byte.
- `charset2lower[256]` and `charset2upper[256]` are fixed byte maps for ASCII and CP861 extended-case pairs.
- `uni2char()` and `char2uni()` are registered in `table` under charset `"cp861"`.

## Control Flow
On module load, `init_nls_cp861()` registers the NLS table. `uni2char()` checks output capacity, calculates the Unicode high and low bytes, selects a reverse lookup page, and emits one byte only when an exact nonzero mapping exists. Otherwise it returns `-EINVAL`.

`char2uni()` reads the first input byte, looks up its Unicode value in `charset2uni`, and returns one consumed byte unless the result is zero. Module unload calls `unregister_nls()` through `exit_nls_cp861()`.

## Dependencies
The file relies on kernel module support, `<linux/nls.h>` for the NLS registry contract, and `<linux/errno.h>` for error returns. Its generated tables are exact mappings derived from Unicode charset data.

## Integration Points
The NLS registry entry `cp861` is used by filesystem code that needs Icelandic legacy filename conversion. The case maps integrate with case-insensitive comparison paths that operate on encoded bytes. Module metadata identifies the table as `NLS Codepage 861 (Icelandic)`.

## Risks
The Icelandic-specific letters must match CP861 exactly; using a nearby Western codepage can pass ASCII tests but break high-byte names. Unicode-to-byte conversion fails for unsupported composed or alternate forms. `char2uni()` does not use `boundlen`. The zero reverse sentinel makes Unicode NUL invalid and makes table holes significant.

## Test/Build Signals
Build signals are successful compilation of the `cp861` table and module lifecycle declarations. Runtime tests should cover Icelandic high-byte letters, ASCII identity, case-folding pairs, symbol/box-drawing mappings, unsupported Unicode failure, zero output buffer handling, and NLS registration/unregistration.
