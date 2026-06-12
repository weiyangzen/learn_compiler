# Research: sources/linux/fs/nls/nls_iso8859-7.c

## Purpose
This file implements ISO 8859-7 Modern Greek as a single-byte kernel NLS module.

## Important APIs/Data Structures
It defines `charset2uni[256]`, reverse pages `page00`, `page02`, `page03`, and `page20`, `page_uni2charset`, `charset2lower`, `charset2upper`, and the `iso8859-7` `nls_table`.

## Control Flow
`uni2char` checks output capacity, looks up the Unicode page, and writes a mapped byte. `char2uni` maps one byte to Unicode and rejects zero entries. Module init/exit only register and unregister the table.

## Dependencies
The file depends on generated mapping data, kernel NLS APIs, module infrastructure, and errno constants.

## Integration Points
The NLS registry exposes this table to filesystems using Greek filenames. The reverse pages cover Greek page 03 plus selected modifier/punctuation pages used by ISO 8859-7.

## Risks
Greek case handling has special characters and accents; table correctness is essential because the code has no contextual logic. Unicode characters outside the selected pages are rejected. No normalization is performed for decomposed accents.

## Test/Build Signals
Tests should cover Greek letters and accented variants, page 20 punctuation, invalid Unicode pages, `boundlen <= 0`, and upper/lower table behavior.
