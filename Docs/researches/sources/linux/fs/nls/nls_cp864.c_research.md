# Research: sources/linux/fs/nls/nls_cp864.c

## Purpose
This file provides the Linux NLS module for code page 864, an Arabic DOS charset. It converts CP864 bytes to Unicode, maps exact Unicode code points back to CP864 bytes, and supplies byte case maps for filesystem name handling.

## Important APIs/Data Structures
- `charset2uni[256]` maps CP864 bytes to Unicode, including ASCII, Arabic characters, symbols, box-drawing entries, and Arabic presentation forms.
- Reverse lookup pages `page00`, `page03`, `page06`, `page22`, `page25`, and `pagefe` cover Latin/symbol, Greek/symbol, Arabic, mathematical, box-drawing, and presentation-form Unicode pages used by the charset.
- `page_uni2charset[256]` dispatches reverse conversion by Unicode high byte.
- `charset2lower[256]` and `charset2upper[256]` provide byte case maps, mainly relevant to ASCII/Latin entries because Arabic has no upper/lowercase distinction.
- The registered `struct nls_table` uses charset `"cp864"`.

## Control Flow
The load path registers the table in `init_nls_cp864()`. `uni2char()` checks for output space, splits the Unicode code point into high and low bytes, finds the reverse page, and emits one byte if the entry is nonzero. Unsupported code points return `-EINVAL`.

`char2uni()` performs direct byte-to-Unicode lookup and rejects zero results. `exit_nls_cp864()` removes the table from the NLS registry.

## Dependencies
The file depends on kernel module declarations, the NLS registry API, and errno definitions. The generated table comment states that reverse mappings are exact, which is important for Arabic presentation-form distinctions.

## Integration Points
The registered charset name `cp864` is the integration point for filesystem mount and filename conversion code. The table can be used by legacy Arabic DOS volume handling, while module metadata identifies it as `NLS Codepage 864 (Arabic)`.

## Risks
Arabic shaping and bidirectional rendering are outside this module; it only maps bytes to code points. The presence of `pagefe` means some byte values map to presentation forms, and substituting base Arabic letters may not round-trip. Reverse conversion rejects Unicode values that are not exact CP864 entries. `char2uni()` assumes one input byte is available, and NUL is treated as invalid by the zero sentinel.

## Test/Build Signals
Build signals include the Arabic and presentation-form reverse pages plus the `cp864` module metadata. Runtime tests should validate Arabic byte round trips, presentation-form mappings from `pagefe`, ASCII behavior, symbol/box-drawing entries, expected case-map behavior, `-EINVAL` for unsupported Arabic forms, and `-ENAMETOOLONG` for insufficient output space.
