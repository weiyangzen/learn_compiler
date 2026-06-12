# Research: sources/linux/fs/nls/nls_ucs2_utils.c

## Purpose
This file provides exported UCS-2 uppercase conversion tables for kernel Unicode helpers, derived from CIFS/server Unicode support.

## Important APIs/Data Structures
It defines and exports `NlsUniUpperTable[512]` and `NlsUniUpperRange[]`. Static range tables include Greek, Cyrillic, extended Cyrillic, extended Latin/Greek, and fullwidth Latin deltas. The file declares module metadata for "NLS UCS-2".

## Control Flow
There are no functions beyond module metadata; behavior is data-driven. Consumers index `NlsUniUpperTable` for low code points or scan `NlsUniUpperRange` for higher ranges, then add the signed delta to the input character.

## Dependencies
The file depends on `linux/fs.h`, `linux/module.h`, `linux/slab.h`, `linux/unaligned.h`, and `nls_ucs2_utils.h`. It exports symbols with `EXPORT_SYMBOL_GPL`.

## Integration Points
The data backs inline UCS-2 functions in `nls_ucs2_utils.h`, especially `UniToupper` and `UniStrupr`. Other GPL kernel code can link against the exported case tables.

## Risks
Case conversion is compressed into signed deltas; incorrect table length or offset values would silently map characters to wrong uppercase forms. The data handles selected Unicode ranges rather than complete modern Unicode case folding. Because the file exports global arrays, ABI expectations matter for in-tree consumers.

## Test/Build Signals
Build should produce exported GPL symbols for both tables. Tests should validate uppercase conversion for ASCII, Latin-1, Greek, Cyrillic, extended Latin, and fullwidth Latin values, including characters outside all ranges that should remain unchanged.
