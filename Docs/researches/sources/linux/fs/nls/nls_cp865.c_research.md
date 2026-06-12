# Research: sources/linux/fs/nls/nls_cp865.c

## Purpose
This file implements the Linux NLS module for code page 865, described as Norwegian and Danish. It translates CP865 filename bytes to Unicode, translates exact Unicode values back to CP865, and exposes byte case-folding tables for filesystem comparisons.

## Important APIs/Data Structures
- `charset2uni[256]` maps CP865 bytes to Unicode, with ASCII plus Scandinavian/Latin characters, symbols, math entries, and box-drawing characters.
- Reverse lookup pages `page00`, `page01`, `page03`, `page20`, `page22`, `page23`, and `page25` cover the Unicode pages represented in the codepage.
- `page_uni2charset[256]` selects reverse lookup pages from the Unicode high byte.
- `charset2lower[256]` and `charset2upper[256]` implement CP865-specific byte case folding.
- `table` registers charset `"cp865"` with `uni2char()`, `char2uni()`, and the case maps.

## Control Flow
`init_nls_cp865()` registers the NLS table. `uni2char()` rejects nonpositive output length, indexes the reverse page by Unicode high byte, and writes the mapped CP865 byte when a nonzero exact mapping exists. Missing mappings return `-EINVAL`.

`char2uni()` maps one input byte through `charset2uni` and returns `-EINVAL` if the mapped Unicode value is zero. On module unload, `exit_nls_cp865()` unregisters the table.

## Dependencies
The implementation depends on Linux module support, `<linux/nls.h>` for the NLS API, and errno definitions. The generated mapping comment notes exact reverse conversion only.

## Integration Points
The NLS registry exposes this module as `cp865` for filesystem code handling Norwegian/Danish DOS filenames. Case-insensitive lookup paths can use the byte folding tables through the registered `nls_table`. Module metadata describes it as `NLS Codepage 865 (Norwegian, Danish)`.

## Risks
CP865 is similar to CP437 but differs in Scandinavian high-byte assignments; using the wrong table can break only localized names. Unicode characters outside the exact CP865 repertoire fail export. The zero sentinel rejects Unicode NUL and marks holes. `char2uni()` ignores `boundlen` and relies on caller discipline.

## Test/Build Signals
Build checks should compile the static tables and module lifecycle symbols. Runtime tests should cover Scandinavian letters, ASCII identity, box-drawing and symbol round trips, upper/lower byte mappings, unsupported Unicode returning `-EINVAL`, no-output-space returning `-ENAMETOOLONG`, and successful `cp865` registration.
