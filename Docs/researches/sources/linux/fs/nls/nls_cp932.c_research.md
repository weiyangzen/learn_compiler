# Research: sources/linux/fs/nls/nls_cp932.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_b550e9d818c7_0001: lines 1-4153
- chunk_1f82e145422d_0002: lines 4154-7934

## Synthesized Findings

### chunk_b550e9d818c7_0001 lines 1-4153

# Chunk Research: chunk_b550e9d818c7_0001

Source: `sources/linux/fs/nls/nls_cp932.c`
Line range: 1-4153

## Scope

This chunk is the beginning of the Linux NLS implementation for Microsoft CP932 / Shift-JIS. It contains file metadata, kernel/NLS includes, generated CP932 lookup tables, the first-level CP932 high-byte dispatch table for byte-to-Unicode conversion, and the start of Unicode-to-CP932 reverse lookup pages. It does not contain the conversion functions, `struct nls_table`, or module init/exit code; those appear later in the same source file.

## APIs and Data Surfaces

- Includes kernel module and NLS dependencies: `<linux/module.h>`, `<linux/kernel.h>`, `<linux/string.h>`, `<linux/nls.h>`, and `<linux/errno.h>`.
- Defines many `static const wchar_t c2u_XX[256]` tables for CP932 double-byte lead bytes. In this range the complete forward tables are:
  `c2u_81`, `c2u_82`, `c2u_83`, `c2u_84`, `c2u_87`, `c2u_88` through `c2u_9F`, `c2u_E0` through `c2u_EA`, `c2u_ED`, `c2u_EE`, and `c2u_FA` through `c2u_FC`.
- Defines `static const wchar_t *page_charset2uni[256]`, a 256-entry high-byte index. Valid CP932 lead bytes point to the matching `c2u_XX` table; unmapped lead bytes are `NULL`.
- Starts reverse mapping data:
  - `u2c_00hi[256 - 0xA0][2]` maps selected Unicode `U+00A0` through `U+00FF` characters to two-byte CP932 sequences.
  - `u2c_03`, `u2c_04`, `u2c_20`, `u2c_21`, `u2c_22`, `u2c_23`, `u2c_24`, `u2c_25`, `u2c_26`, `u2c_30`, `u2c_32`, `u2c_33`, and `u2c_4E` through the beginning of `u2c_6B` are Unicode high-byte pages, each laid out as 512 bytes so each low-byte slot stores a two-byte CP932 result.
- All symbols in this chunk are `static const`, so they are file-local read-only table data. The externally visible NLS API is not established in this chunk.

## Control Flow

There is no executable control flow in this line range. Behavior is table-driven and will be realized by later conversion routines.

The visible forward-mapping structure implies this flow for CP932 double-byte decoding:

1. Use the first byte as an index into `page_charset2uni`.
2. If the selected page pointer is `NULL`, the lead byte has no table in this generated mapping set.
3. Otherwise use the second byte as an index into the selected `c2u_XX[256]` table.
4. A `0x0000` entry represents an unmapped byte pair.

The reverse-mapping structure implies this flow for Unicode encoding:

1. Use the Unicode high byte to select a `u2c_XX` page in a later page index.
2. Use the Unicode low byte to address a pair of bytes in that 512-byte page.
3. A `{0x00, 0x00}` or `0x00, 0x00` pair represents no CP932 mapping for that Unicode code point.

## State and Invariants

- The forward tables are immutable generated data. Each table has 256 entries, so byte values can index directly without range normalization after the correct lead-byte page is chosen.
- `page_charset2uni` is sparse. CP932 lead-byte ranges covered here include `0x81-0x84`, `0x87-0x9F`, `0xE0-0xEA`, `0xED-0xEE`, and `0xFA-0xFC`; other indexes remain `NULL`.
- `0x0000` is used as the sentinel for invalid or unmapped CP932 byte pairs. This creates a convention that later code must treat table zero as "not found", not as a valid decoded NUL from a double-byte sequence.
- Reverse tables store two output bytes per Unicode low-byte slot. Their array size of 512 enforces `2 * 256` storage.
- This chunk ends in the middle of `u2c_6B`; the table is not complete within the requested line range.

## Dependencies

- Depends on kernel `wchar_t` and NLS definitions from the included Linux headers.
- Depends on the Linux NLS conversion contract outside this chunk, most likely the later `uni2char` and `char2uni` callbacks referenced by table naming and file role.
- The generated data depends semantically on Microsoft CP932 mapping data mentioned in the file header. The source URL in the header is historical context, not runtime behavior.

## Risks

- The tables are large and generated; hand edits are high risk because one wrong value silently changes filename/string transcoding behavior.
- Sparse `NULL` page entries require later callers to check page presence before indexing. Missing checks would cause null pointer dereferences.
- `0x0000` as an unmapped sentinel requires later code to distinguish invalid double-byte mappings from any single-byte NUL handling implemented elsewhere.
- CP932 has vendor extensions and compatibility mappings, visible in pages such as `0xFA-0xFC` and Unicode compatibility/private-style values such as `U+FAxx`. Round-trip behavior may be intentionally non-obvious and should be validated against the full generated mapping, not assumed from Unicode names alone.
- This chunk’s reverse tables are incomplete because the line range cuts off inside `u2c_6B`; any analysis of Unicode-to-CP932 coverage must be merged with later chunks.

## Unresolved Cross-Chunk References

- The actual `char2uni` decoding function is outside this chunk. It should confirm how single-byte ASCII/kana, bound-length handling, `page_charset2uni`, and `0x0000` sentinel failures are handled.
- The actual `uni2char` encoding function is outside this chunk. It should confirm how `u2c_00hi`, the reverse page tables, ASCII fast paths, unmapped returns, and output buffer length checks are handled.
- The reverse page index, likely mapping Unicode high bytes to `u2c_XX` arrays, starts after this chunk. It is needed to know which reverse tables in this chunk are reachable.
- Case-conversion tables and the exported `struct nls_table` are outside this range. They are needed to understand lower/upper callbacks and module registration behavior.
- `u2c_6B` continues beyond line 4153, so this chunk cannot independently verify the initializer is complete or correctly terminated.


### chunk_1f82e145422d_0002 lines 4154-7934

# Chunk Research: chunk_1f82e145422d_0002

Source: `sources/linux/fs/nls/nls_cp932.c`, lines 4154-7934.

## Scope

This chunk is the tail half of the Linux NLS CP932/Shift-JIS conversion module. It begins mid-definition inside the Unicode page `u2c_6B` table and continues through the end of the source file. Most of the range is generated-style static lookup data for Unicode-to-CP932 conversion. The final section binds that data, the earlier charset-to-Unicode data, and ASCII case-folding tables into the kernel `struct nls_table` registered as charset `cp932` with alias `sjis`.

The file ends at line 7934, so this chunk also contains the module init/exit registration hooks and module metadata.

## APIs and Entry Points

- `u2c_6B` tail, plus `u2c_6C` through `u2c_9F`, `u2c_DC`, `u2c_F9`, `u2c_FA`, and `u2c_FF`: static `unsigned char` lookup pages indexed by low Unicode byte. Each logical Unicode code point entry stores two CP932 bytes at offsets `cl * 2` and `cl * 2 + 1`; `0x00, 0x00` is the unmapped sentinel.
- `page_uni2charset[256]`: dispatch table from high Unicode byte to the matching `u2c_*` page. It covers sparse Unicode pages including `0x03`, `0x04`, `0x20`-`0x26`, `0x30`, `0x32`, `0x33`, `0x4E`-`0x9F`, `0xDC`, `0xF9`, `0xFA`, and `0xFF`.
- `charset2lower[256]` and `charset2upper[256]`: byte-oriented case maps supplied to VFS/NLS users. They only fold ASCII letters; CP932 bytes `0x80`-`0xFF` are identity-mapped.
- `uni2char(const wchar_t uni, unsigned char *out, int boundlen)`: kernel NLS callback converting one Unicode code point to one or two CP932 bytes.
- `char2uni(const unsigned char *rawstring, int boundlen, wchar_t *uni)`: kernel NLS callback converting one CP932 byte sequence to one Unicode code point.
- `table`: `struct nls_table` advertising `.charset = "cp932"`, `.alias = "sjis"`, the two conversion callbacks, and the case maps.
- `init_nls_cp932()` and `exit_nls_cp932()`: module lifecycle hooks calling `register_nls(&table)` and `unregister_nls(&table)`.
- `module_init`, `module_exit`, `MODULE_DESCRIPTION`, `MODULE_LICENSE`, and `MODULE_ALIAS_NLS(sjis)` expose this as the kernel NLS module for Shift-JIS.

## Control Flow

Most of the chunk has no executable control flow; it is static table initialization.

`uni2char()` performs these branches:

- Rejects empty output buffers with `-ENAMETOOLONG`.
- Handles Unicode halfwidth katakana and related fullwidth forms `U+FF61` through `U+FF9F` as one CP932 byte by adding `0x40`, producing `0xA1` through `0xDF`.
- Uses `page_uni2charset[ch]` when the high Unicode byte has a table. The callback requires at least two output bytes before reading the per-page entry, emits `uni2charset[cl * 2]` and `[cl * 2 + 1]`, returns `2` for nonzero mappings, and returns `-EINVAL` for `0x00,0x00`.
- Handles high byte `0x00` separately: ASCII `U+0000` through `U+007F` maps to one identical byte; `U+00A0` through `U+00FF` can map through the earlier `u2c_00hi` table; unsupported Latin-1 values return `-EINVAL`.
- Any other Unicode page returns `-EINVAL`.

`char2uni()` performs the inverse dispatch:

- Rejects empty input buffers with `-ENAMETOOLONG`.
- Maps ASCII bytes `0x00` through `0x7F` directly to the same Unicode value.
- Maps one-byte CP932 halfwidth katakana range `0xA1` through `0xDF` to `U+FF61` through `U+FF9F` by subtracting `0x40` and ORing with `0xFF00`.
- Requires two input bytes for all other non-ASCII input.
- Uses the first CP932 byte as an index into the earlier `page_charset2uni` table and the second byte as the page offset. If the page exists and `cl` is nonzero, it returns the looked-up Unicode value unless that value is `0x0000`; otherwise it returns `-EINVAL`.

Module control flow is simple: module load calls `register_nls(&table)` and propagates that return code; module unload calls `unregister_nls(&table)`.

## State

All persistent state in this chunk is read-only conversion metadata except for the NLS registration side effect:

- Unicode-to-charset pages encode CP932 lead/trail byte pairs for many CJK, symbol, compatibility, and private/special Unicode pages. The chunk covers the second half of the dense CJK page run: the tail of Unicode page `0x6B`, pages `0x6C`-`0x9F`, special page `0xDC`, compatibility/private pages `0xF9` and `0xFA`, and fullwidth/halfwidth page `0xFF`.
- `u2c_FF` is structurally important: it maps fullwidth punctuation and alphanumerics to Shift-JIS bytes, maps `U+FF61`-style halfwidth values in the table for some entries, while `uni2char()` has a faster special case for `U+FF61`-`U+FF9F`.
- `u2c_DC` is intentionally tiny despite declaring `[512]`; C zero-initialization fills the rest, making all entries unmapped.
- `u2c_F9` and `u2c_FA` are sparse compatibility/private mapping pages with isolated CP932 extension mappings.
- `charset2lower` and `charset2upper` only alter ASCII A-Z/a-z. This means case-insensitive users of the NLS table do not case-fold Japanese bytes or fullwidth Latin code points at the byte-table level.
- `table` is the only object handed to outside kernel infrastructure. It contains pointers to static functions and tables in this compilation unit.

## Dependencies

- Kernel headers from the top of the file provide all external types/macros used here: `wchar_t`, `struct nls_table`, `register_nls`, `unregister_nls`, `module_init`, `module_exit`, `MODULE_*`, `__init`, `__exit`, `ENAMETOOLONG`, and `EINVAL`.
- `char2uni()` depends on `page_charset2uni` and all `c2u_*` tables defined before this chunk. The source line range only contains uses of those objects, not their definitions.
- `uni2char()` depends on earlier Unicode-to-charset pages `u2c_03`, `u2c_04`, `u2c_20`-`u2c_6A`, and `u2c_00hi` defined before this chunk. It also depends on this chunk's `u2c_6B` tail and later `u2c_*` pages through `page_uni2charset`.
- The conversion contract is the Linux NLS callback ABI: positive return values are consumed input/output byte counts, while negative values are errno-style failures.
- The module depends on the kernel NLS registry to route filesystem charset requests for `cp932` or alias `sjis` to this table.

## Risks and Edge Cases

- The chunk begins at line 4154 inside `u2c_6B`; the first half of that table is outside the chunk. Any validation of Unicode page `0x6B` must combine both chunks.
- The table declarations mostly use `[512]` but several late sparse pages initialize far fewer bytes. This is valid C because the rest is zero-initialized, but scripts that infer valid low-byte ranges from visible initializer length can misread the data.
- `uni2char()` checks `boundlen < 2` before detecting that a table entry is unmapped. A Unicode value from a supported page with no CP932 mapping returns `-ENAMETOOLONG` when only one output byte is available, even though it would return `-EINVAL` with a two-byte buffer.
- For `ch == 0` and `cl >= 0xA0`, `uni2char()` writes `out[0]` and `out[1]` from `u2c_00hi` without first checking `boundlen >= 2`. The only prior guard is `boundlen <= 0`. This is an apparent buffer-bound risk in this code path if a caller passes `boundlen == 1` for Latin-1 values `U+00A0`-`U+00FF`.
- `char2uni()` treats second byte `0x00` as invalid before table lookup. This is consistent with multibyte CP932 encoding but means table entries at offset zero cannot be represented through that path.
- Both conversion functions use `0x0000` / `0x00,0x00` as unmapped sentinels. ASCII NUL is only supported through the explicit ASCII path, not through page tables.
- The callbacks do not validate `out`, `rawstring`, or `uni` pointers. They rely on kernel NLS callers to pass valid storage.
- The fullwidth/halfwidth special casing in `uni2char()` must remain consistent with `char2uni()`'s `0xA1`-`0xDF` shortcut and with entries in `u2c_FF`; drift would create asymmetric round trips.
- The case maps are byte-only and ASCII-only. That is probably intentional for NLS filename folding, but it should not be mistaken for Unicode case folding.

## Unresolved Cross-Chunk References

- The definitions of `page_charset2uni`, every `c2u_*` charset-to-Unicode page, and `u2c_00hi` are in earlier lines and are required to fully understand `char2uni()` and the Latin-1 branch of `uni2char()`.
- The definitions of `u2c_03` through the first half of `u2c_6B` are in earlier chunks. `page_uni2charset` references them directly, so a per-file report must merge those chunks before claiming complete Unicode-to-CP932 coverage.
- This chunk does not show the includes at lines 10-14, so the exact external declarations for NLS registration and errno values are outside the requested range.
- The kernel callers that enforce buffer sizing and pointer validity are outside this file. That is especially relevant to the `boundlen == 1` Latin-1 branch noted above.
- The generated source of these mapping tables is not visible here, so correctness against the CP932 standard or Windows-31J compatibility mappings cannot be proven from this chunk alone.

