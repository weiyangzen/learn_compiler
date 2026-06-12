# Research: sources/linux/fs/nls/nls_cp775.c

## Purpose
This file provides the Linux NLS implementation for code page 775, described as a Baltic Rim charset. It lets filesystem code translate stored CP775 filename bytes to Unicode, translate exact Unicode values back to CP775 bytes, and perform codepage-specific byte case folding.

## Important APIs/Data Structures
- `charset2uni[256]` maps CP775 bytes to Unicode, including ASCII, Baltic Latin letters with diacritics, punctuation, currency, and box-drawing entries.
- Reverse lookup pages `page00`, `page01`, `page20`, `page22`, and `page25` are the Unicode page tables used for exact Unicode-to-byte conversion.
- `page_uni2charset[256]` selects a reverse page by Unicode high byte and uses `NULL` for pages outside CP775 coverage.
- `charset2lower[256]` and `charset2upper[256]` encode byte case pairs for ASCII and Baltic extended letters.
- The NLS callbacks are `uni2char()` and `char2uni()`, registered through a `struct nls_table` whose `.charset` is `"cp775"`.

## Control Flow
`init_nls_cp775()` registers the table when the module loads. For Unicode-to-byte conversion, `uni2char()` checks that at least one output byte is available, splits the Unicode value into high and low bytes, and looks up the appropriate reverse page. A nonzero slot is written to `out[0]` and returns length 1; a missing page or zero slot returns `-EINVAL`.

For byte-to-Unicode conversion, `char2uni()` indexes `charset2uni` with the first raw byte and returns one consumed byte unless the result is `0x0000`. `exit_nls_cp775()` unregisters the table during module unload.

## Dependencies
The implementation depends on the kernel module framework, Linux NLS registration API, and errno definitions. Its generated tables are based on Unicode charset data with exact reverse mappings only.

## Integration Points
The file integrates through the NLS registry as charset `cp775`. Filesystems handling Baltic-encoded legacy volumes can request this table for filename conversion and case-insensitive operations. The module is identified by `MODULE_DESCRIPTION("NLS Codepage 775 (Baltic Rim)")`.

## Risks
Baltic letters outside CP775's exact repertoire will be rejected on export even when they look close to supported letters. Reverse lookup uses zero as an unmapped marker, which also prevents successful conversion of Unicode NUL. Case-folding correctness depends entirely on the static tables, so generated-table drift would affect lookup semantics. `char2uni()` assumes a valid one-byte input buffer.

## Test/Build Signals
Build checks should ensure the `cp775` table and module declarations compile. Runtime checks should cover ASCII, selected Baltic uppercase/lowercase pairs, box-drawing mappings, unsupported Unicode returning `-EINVAL`, output length failure returning `-ENAMETOOLONG`, and successful NLS registration under `cp775`.
