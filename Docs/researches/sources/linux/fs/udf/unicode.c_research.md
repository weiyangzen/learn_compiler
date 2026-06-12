# Research: sources/linux/fs/udf/unicode.c

## Purpose
`unicode.c` converts filenames between Linux UTF-8 or configured NLS charset and OSTA Compressed Unicode CS0. It also performs UDF filename translation/mangling for illegal or truncated names.

## Important APIs/Data Structures
- `get_utf16_char()` decodes one CS0 character, including UTF-16 surrogate pairs.
- `udf_name_conv_char()` converts one decoded Unicode character to output charset and tracks whether a CRC suffix is needed.
- `udf_name_from_CS0()` converts CS0 to Linux-visible names and optionally applies translation/mangling.
- `udf_name_to_CS0()` converts Linux input names into CS0, selecting 8-bit or 16-bit compression and surrogate pairs.
- `udf_dstrCS0toChar()`, `udf_get_filename()`, and `udf_put_filename()` are exported wrappers.

## Control Flow
CS0 decode validates the compression id (`8` or `16`), strips the compression byte, checks length alignment, optionally identifies a short extension, converts characters, replaces illegal characters with `_`, and appends a `#` plus four uppercase hex CRC digits when translation or truncation requires uniqueness.

CS0 encode starts in 8-bit compressed mode, retries in 16-bit mode if a character exceeds `0xff`, emits surrogate pairs for non-BMP code points, and returns zero when the output buffer is too small.

## Dependencies
This file depends on `s_nls_map` in `udf_sb_info`, Linux UTF conversion helpers, NLS conversion callbacks, CRC-ITU-T, hex helpers, and UDF name-length constants.

## Integration Points
`namei.c` uses `udf_get_filename()` for lookup and `udf_put_filename()` for creating directory entries and symlink path components. `super.c` uses `udf_dstrCS0toChar()` for volume identifiers. Symlink decoding also uses `udf_get_filename()`.

## Risks
Filename conversion is lossy when characters are illegal, unconvertible in the selected NLS map, too long, or conflict with `.`/`..`; CRC mangling preserves uniqueness but changes visible names. Input length or compression-code corruption can return `-EINVAL` or `-EIO`, affecting directory lookup. UTF-16 surrogate handling is strict and rejects malformed pairs.

## Test/Build Signals
Useful tests include UTF-8 and non-UTF NLS mounts, ASCII names, non-BMP characters, illegal slash/NUL-like cases, names requiring CRC mangling, extension preservation, overlong names, invalid compression codes, malformed surrogate pairs, and volume dstring truncation. Build coverage requires NLS and UTF conversion APIs.

