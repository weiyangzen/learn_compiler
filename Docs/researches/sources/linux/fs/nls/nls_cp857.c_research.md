# Research: sources/linux/fs/nls/nls_cp857.c

## Purpose
This file implements the Linux NLS table for code page 857, a Turkish DOS charset. It supports byte-to-Unicode filename decoding, exact Unicode-to-CP857 encoding, and byte case-folding data needed for Turkish legacy filesystem names.

## Important APIs/Data Structures
- `charset2uni[256]` maps CP857 bytes to Unicode, including ASCII, Turkish-specific Latin letters, and box-drawing characters.
- Reverse lookup pages `page00`, `page01`, and `page25` cover Latin-1, Latin Extended-A, and box/block drawing values used by CP857.
- `page_uni2charset[256]` points Unicode high-byte pages to the reverse tables.
- `charset2lower[256]` and `charset2upper[256]` provide codepage-local case conversion for ASCII and Turkish high-byte letters.
- `uni2char()`, `char2uni()`, and `struct nls_table table` expose the conversion contract under charset `"cp857"`.

## Control Flow
During module initialization, `init_nls_cp857()` calls `register_nls(&table)`. `uni2char()` validates that an output byte can be written, indexes `page_uni2charset` by the Unicode high byte, then indexes the selected page by the low byte. A nonzero result is written to `out[0]`; missing mappings return `-EINVAL`.

`char2uni()` performs the inverse direction as a direct table lookup from the first input byte and rejects `0x0000`. `exit_nls_cp857()` unregisters the table.

## Dependencies
The file uses Linux module infrastructure, the NLS table API, and errno constants. The generated data follows Unicode charset source tables and only supports exact Unicode-to-codepage mappings.

## Integration Points
The module integrates as charset `cp857` in the kernel NLS registry. Filesystems that expose a `cp857` mount charset can use these callbacks and case maps for Turkish DOS filenames. Module metadata identifies it as `NLS Codepage 857 (Turkish)`.

## Risks
Turkish casing has locale-sensitive semantics, but this module only supplies fixed byte maps for the codepage. Unicode characters that look like Turkish letters but are outside CP857 will be rejected during export. The use of zero as the unmapped marker prevents Unicode NUL conversion. `char2uni()` assumes the caller passed at least one input byte.

## Test/Build Signals
Build signals include a valid `cp857` `nls_table` and module init/exit symbols. Runtime tests should cover Turkish high-byte letters, ASCII identity, case maps for dotted/dotless-I-related bytes present in the table, box drawing, unsupported Unicode returning `-EINVAL`, and `uni2char()` returning `-ENAMETOOLONG` for no output space.
