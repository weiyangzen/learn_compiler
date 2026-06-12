# Research: sources/linux/fs/nls/nls_cp949.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_ca807bdf9023_0001: lines 1-3982
- chunk_f49ed29ca3b3_0002: lines 3983-8202
- chunk_9a3e75ba6d46_0003: lines 8203-12443
- chunk_ff197b151f27_0004: lines 12444-13947

## Synthesized Findings

### chunk_ca807bdf9023_0001 lines 1-3982

# Chunk Research: chunk_ca807bdf9023_0001

Source path: `sources/linux/fs/nls/nls_cp949.c`  
Line range: 1-3982

## Scope

This chunk covers the header comment, Linux kernel/NLS includes, and the first large block of CP949 charset-to-Unicode conversion tables. The file is generated table data for the Linux NLS Korean CP949/EUC-KR module. Within this line range there are no executable functions, module init/exit hooks, or exported symbols; the only defined objects are `static const wchar_t` lookup arrays.

The complete tables visible in this chunk are `c2u_81` through `c2u_F0`, with the sequence skipping `c2u_C9`. The chunk then begins `c2u_F1` at line 3968 and stops at line 3982, inside that initializer after the `0x68-0x6F` row. The rest of `c2u_F1` and all later conversion machinery are outside this chunk.

## APIs And Entry Points

- No callable API or kernel module entry point is defined in lines 1-3982.
- The visible data API is a set of file-local, immutable tables named by CP949 lead byte: `c2u_81`, `c2u_82`, ..., `c2u_F0`, plus the partial `c2u_F1`.
- Each table has 256 `wchar_t` slots. The expected lookup shape is "lead byte selects the table, trail byte indexes the 256-entry row"; the stored value is the Unicode code point.
- `0x0000` is used heavily as an unmapped/invalid sentinel. The lower portions of many tables are empty, especially byte ranges below common CP949 trail ranges.
- The first group (`c2u_81` onward) maps extended Korean Hangul syllable ranges beginning around Unicode `0xAC02`. Later visible tables include symbol, kana, Hangul Jamo, CJK ideograph, and Hanja mappings.

## Control Flow

There is no runtime control flow in this chunk. Compilation only emits static constant data into the object file.

The implicit data-flow contract is table lookup:

1. A later decoder identifies a non-ASCII CP949 lead byte.
2. It selects the matching `c2u_XX` table.
3. It indexes the table with the following byte.
4. A nonzero `wchar_t` is returned as the Unicode result; `0x0000` indicates no mapping or an invalid byte pair.

Because this chunk contains only definitions, all actual branch behavior for bounds checks, invalid sequences, ASCII handling, and return lengths is deferred to later code.

## State And Invariants

- All state in this chunk is immutable `static const` table data. There is no mutable global state, locking, allocation, or reference counting here.
- Every complete `c2u_*` table in the chunk is declared with 256 entries and is arranged in commented eight-byte rows (`0x00-0x07`, ..., `0xF8-0xFF`), which makes the low byte index visually auditable.
- Table names encode the high byte of a CP949 two-byte sequence. For example, `c2u_81[x]` maps byte pair `0x81 x`.
- `0x0000` is not a valid mapped Unicode result in this context; it acts as the "no character" value that later conversion code must reject.
- The chunk boundary violates initializer completeness for local reasoning: `c2u_F1` is open and incomplete at line 3982, so this chunk alone is not a valid compilable prefix of the file.

## Dependencies

- Kernel headers included here provide required types and module/NLS interfaces: `<linux/module.h>`, `<linux/kernel.h>`, `<linux/string.h>`, `<linux/nls.h>`, and `<linux/errno.h>`.
- `wchar_t` and the NLS table contracts come from Linux kernel infrastructure included through the headers above.
- Later code in this same source file is expected to consume these tables from charset-to-Unicode conversion routines and registration of an `nls_table`.
- The table contents depend on an externally generated Microsoft CP949 mapping source, as noted by the file header comment.

## Risks

- Any single numeric entry change can silently corrupt filename conversion for exactly one CP949 byte pair. Because this is generated dense data, manual edits are high risk.
- Missing or extra entries in a 256-slot initializer would shift subsequent mappings or trigger compiler diagnostics; preserving table width is essential.
- `0x0000` sentinel handling is fragile across chunks. If later code treats `0x0000` as a valid character rather than an unmapped marker, invalid byte pairs could decode as NUL.
- The skipped `c2u_C9` table must be intentional and reflected in the later page-dispatch table. A dispatch entry pointing at a nonexistent or wrong page would break all `0xC9xx` handling.
- Since this chunk ends inside `c2u_F1`, any independent tooling that processes chunks as standalone C fragments must account for the partial initializer.
- The file is generated from an external mapping; regenerating with a different source revision could produce broad diffs that are hard to audit manually.

## Unresolved Cross-Chunk References

- `c2u_F1` continues after line 3982; this chunk only includes entries through low-byte range `0x68-0x6F`.
- Subsequent `c2u_*` tables after `c2u_F1`, if any, are outside this chunk.
- The dispatch structure that maps lead bytes to these `c2u_*` arrays is outside this range, so exact handling of absent pages such as `c2u_C9` is unresolved here.
- The `char2uni` implementation that consumes `c2u_*` data, including length checks and invalid-sequence behavior, is not visible in this chunk.
- The reverse Unicode-to-CP949 tables and `uni2char` implementation are outside this chunk, so round-trip consistency cannot be verified from this range alone.
- Module registration, aliases, license metadata, and integration with the Linux NLS subsystem are not visible in this chunk.


### chunk_f49ed29ca3b3_0002 lines 3983-8202

# Chunk Research: chunk_f49ed29ca3b3_0002

Source: `sources/linux/fs/nls/nls_cp949.c`  
Line range: 3983-8202

## Scope

This chunk is a generated data-table section of the Linux NLS `cp949` charset implementation. It contains no executable functions, but it defines static lookup tables that are later consumed by the file's `char2uni()` and `uni2char()` conversion callbacks.

The chunk begins in the middle of `c2u_F1[256]` and ends in the middle of `u2c_7A[512]`, so both boundaries depend on adjacent chunks for complete table definitions.

## APIs and Data Surfaces

- `c2u_F1[256]` tail, lines 3983-4002: completes the CP949 lead-byte `0xF1` charset-to-Unicode page. The declaration starts before this chunk at line 3968.
- `c2u_F2[256]` through `c2u_FD[256]`, lines 4004-4434: complete charset-to-Unicode pages for CP949 lead bytes `0xF2` through `0xFD`.
- `page_charset2uni[256]`, lines 4436-4469: dispatch table indexed by the first CP949 byte. Most low indexes are `NULL`; valid double-byte pages include `0x81` through `0xFD`, with visible gaps such as `0xC9`, `0xFE`, and `0xFF`.
- `u2c_01[512]` through `u2c_79[512]`, lines 4471-8193: Unicode-to-CP949 reverse pages for Unicode high bytes `0x01`, `0x02`, `0x03`, `0x04`, `0x11`, `0x20`-`0x26`, `0x30`-`0x33`, and `0x4E`-`0x79`.
- `u2c_7A[512]` head, lines 8195-8202: starts the Unicode high-byte `0x7A` reverse page. The table continues after this chunk.

The `c2u_*` arrays store `wchar_t` Unicode scalar values by low-byte index. `0x0000` entries represent unmapped or invalid byte positions, not the NUL character in normal double-byte decoding.

The `u2c_*` arrays store two bytes per Unicode low-byte index, hence 512 bytes per page. For Unicode `uni`, callers use `cl = uni & 0xFF`; the encoded CP949 result is at `table[cl * 2]` and `table[cl * 2 + 1]`. A pair of `0x00, 0x00` marks an unmapped Unicode code point.

## Control Flow

There is no local branching or function-level control flow in this chunk. Runtime control flow is table-driven:

- In later `char2uni()`, the first CP949 byte selects `page_charset2uni[ch]`; if that pointer is non-`NULL` and the second byte is nonzero, the second byte indexes the selected `c2u_*` page.
- In later `uni2char()`, the Unicode high byte selects `page_uni2charset[ch]`; that dispatch table is outside this chunk but references many `u2c_*` arrays defined here.
- Invalid forward entries are detected when a `c2u_*` lookup returns `0x0000`.
- Invalid reverse entries are detected when a `u2c_*` lookup yields the two-byte pair `0x00, 0x00`.

The chunk's only dispatch structure, `page_charset2uni`, is therefore the visible bridge from byte-oriented CP949 input to the generated `c2u_*` data pages.

## State

All state in this chunk is file-local, `static const`, and read-only:

- `c2u_*` tables are immutable forward mappings.
- `page_charset2uni` is an immutable pointer table.
- `u2c_*` tables are immutable reverse mappings.

There is no mutable global state, allocation, locking, reference counting, or per-call cache in this chunk. The conversion state is entirely implicit in caller-provided input bytes and the selected table index.

## Dependencies

Visible type dependencies:

- `wchar_t` for Unicode entries in `c2u_*` tables.
- `unsigned char` for encoded CP949 byte pairs in `u2c_*` tables.

Cross-table dependencies:

- `page_charset2uni` references `c2u_81` through `c2u_FD`. Many referenced `c2u_*` pages are defined before this chunk; `c2u_F2` through `c2u_FD` are defined in this chunk; `c2u_F1` is split across the previous chunk and this one.
- `u2c_*` tables defined here are later referenced by `page_uni2charset`, which is outside this chunk.
- The conversion routines, NLS registration structure, and module init/exit code are outside this chunk.

## Risks

- Boundary split risk: this chunk starts inside `c2u_F1` and ends inside `u2c_7A`. Any automated extraction or regeneration must preserve the missing prefix/suffix from adjacent chunks.
- Generated-table correctness risk: the file comment says the tables were automatically generated from a Microsoft mapping source. Manual edits to individual values can silently create asymmetric mappings between `c2u_*` and `u2c_*`.
- Sentinel ambiguity risk: `0x0000` in `c2u_*` and `0x00, 0x00` in `u2c_*` are treated as invalid mappings by later code. A real mapping to U+0000 is therefore not representable through these double-byte table paths.
- Sparse-page risk: `page_charset2uni` intentionally contains `NULL` pages and invalid holes. Later `char2uni()` falls back to treating an unrecognized first byte as a one-byte character, so an incorrect `NULL` entry changes error behavior into single-byte decoding.
- Index-shape risk: `u2c_*` tables require exactly two bytes per low-byte value. Any missing or extra initializer shifts all later mappings in that page.

## Unresolved Cross-Chunk References

- The declaration and first half of `c2u_F1[256]` are above line 3983.
- The `c2u_81` through `c2u_F0` tables referenced by `page_charset2uni` are mostly outside this chunk.
- `u2c_7A[512]` continues after line 8202, and `u2c_7B` and later reverse pages are outside this chunk.
- `page_uni2charset[256]`, which binds the `u2c_*` pages to `uni2char()`, is below this chunk.
- `char2uni()`, `uni2char()`, `charset2lower`, `charset2upper`, and the `struct nls_table` registration are below this chunk.


### chunk_9a3e75ba6d46_0003 lines 8203-12443

# Chunk Research: chunk_9a3e75ba6d46_0003

Source path: `sources/linux/fs/nls/nls_cp949.c`  
Line range: 8203-12443

## Scope

This chunk is a data-table slice of the Linux NLS CP949/EUC-KR converter. It contains part of the Unicode-to-CP949 lookup table set used when converting Unicode code points to encoded bytes. There are no functions, macros, module declarations, or mutable variables in this line range.

The chunk starts inside `u2c_7A`, fully covers many `u2c_XX` tables, and ends inside `u2c_C6`.

## APIs and Data Definitions

Visible definitions are `static const unsigned char u2c_XX[512]` arrays. Each array maps one high Unicode byte page `0xXX` to CP949 byte pairs, with the low Unicode byte as the index.

Partially visible definitions:

- `u2c_7A`: begins before this chunk and closes at line 8261.
- `u2c_C6`: starts at line 12405 and continues beyond this chunk.

Fully visible definitions:

- `u2c_7B` through `u2c_9F`, covering Unicode high-byte pages `0x7B`-`0x9F`.
- `u2c_AC` through `u2c_C5`, covering Unicode high-byte pages `0xAC`-`0xC5`.

Each table has 512 bytes, arranged as 256 two-byte encoded output slots. A slot of `0x00, 0x00` represents an unmapped Unicode code point. Nonzero pairs are CP949/EUC-KR output bytes, for example many Hangul syllable pages in the `u2c_AC`-`u2c_C5` range contain dense pairs such as `0xB0, 0xA1` and subsequent CP949 extensions.

## Control Flow

No direct control flow exists in this chunk. The data participates in conversion flow defined later in the file:

1. `uni2char()` splits a Unicode value into `ch = (uni >> 8) & 0xFF` and `cl = uni & 0xFF`.
2. It reads `page_uni2charset[ch]` to select a `u2c_XX` table.
3. It reads `uni2charset[cl * 2]` and `uni2charset[cl * 2 + 1]` to fill the output byte buffer.
4. If both bytes are zero, it reports `-EINVAL`; otherwise it returns two bytes written.

Therefore this chunk supplies table targets for the later dispatch array, but the actual indexing, bounds checks, and error handling are outside the chunk.

## State

All state in this chunk is immutable file-local static data:

- `static` limits symbol visibility to this translation unit.
- `const` places the mapping data in read-only storage.
- There is no runtime initialization, mutation, allocation, reference counting, or locking.

The only semantic state encoded by the arrays is whether each Unicode code point is mapped. That state is represented by either a nonzero two-byte CP949 sequence or the `0x00, 0x00` unmapped sentinel.

## Dependencies

Internal dependencies visible by context:

- The arrays depend on the naming convention expected by the later `page_uni2charset[256]` dispatch table.
- Their fixed length of 512 bytes depends on `uni2char()` using a low-byte index multiplied by two.
- The `0x00, 0x00` sentinel depends on `uni2char()` treating that exact pair as `-EINVAL`.

External/file-level dependencies not defined in this chunk:

- `wchar_t` input type and Linux errno values are used by later conversion functions.
- The NLS registration path and `struct nls_table` live after the table region.
- Reverse CP949-to-Unicode tables (`c2u_*` and `page_charset2uni`) live before this chunk and are not visible here.

## Risks

- Table corruption is high impact: a single byte error silently maps a Unicode code point to the wrong CP949 sequence or makes a valid character unmappable.
- The chunk boundary splits two arrays. Any chunk merge or review must preserve the leading part of `u2c_7A` and trailing part of `u2c_C6`; validating only this span cannot prove those arrays are complete.
- The fixed 512-byte layout is implicit. Adding or removing one byte would shift all following low-byte mappings while still looking like ordinary initializer data in local review.
- The sentinel `0x00, 0x00` is also a valid C initializer pattern, so missing mappings and accidental zeroing are visually hard to distinguish.
- This chunk has no local self-checks. Correctness depends on generated-table provenance or comparison against a known CP949 mapping source.

## Unresolved Cross-Chunk References

- The opening of `u2c_7A` is in the previous chunk; this chunk only contains its final initializer rows and closing brace.
- The remainder and closing brace of `u2c_C6` are in the next chunk.
- The later `page_uni2charset` table must include pointers to the arrays defined here for any page that should be searchable by `uni2char()`.
- The later `uni2char()` implementation defines the runtime meaning of these arrays, including buffer-length handling and invalid-code return values.
- Earlier chunks define the opposite-direction CP949-to-Unicode mapping tables; this chunk alone cannot confirm bidirectional consistency.


### chunk_ff197b151f27_0004 lines 12444-13947

# Chunk Research: chunk_ff197b151f27_0004

Source path: `sources/linux/fs/nls/nls_cp949.c`
Line range: 12444-13947

## Scope

This chunk is the final portion of the CP949/EUC-KR NLS implementation. It starts inside the generated Unicode-to-charset table `u2c_C6`, completes the remaining generated reverse mapping tables through selected Unicode high-byte pages, builds the `page_uni2charset` dispatcher, defines byte case-folding tables, implements the `uni2char` and `char2uni` callbacks, and registers the resulting `struct nls_table` as a loadable Linux NLS module.

The range is mostly static generated data. The executable code is limited to the two conversion callbacks and module init/exit registration wrappers.

## APIs And Data Defined

Visible generated Unicode-to-charset tables:

- Tail of `u2c_C6`: the chunk begins at Unicode low-byte offsets `0x94-0xff` for high byte `0xc6`; the declaration and earlier entries are before this chunk.
- Complete dense 512-byte tables `u2c_C7` through `u2c_D7`: each table maps one Unicode high-byte page to 256 two-byte CP949 sequences by indexing `low_byte * 2`.
- Sparse table `u2c_DC`: explicitly initializes only the first four low-byte entries to `0x00,0x00`, leaving the rest zero-filled by C static initialization.
- Dense table `u2c_F9`: maps Unicode page `0xf9` to CP949 byte pairs.
- Sparse table `u2c_FA`: explicitly initializes low-byte offsets `0x00-0x2f`, with zero pairs marking unmappable entries and omitted entries zero-filled.
- Sparse table `u2c_FF`: maps fullwidth/presentation-form Unicode page entries, including fullwidth ASCII-like symbols and Hangul jamo ranges, with zero pairs for unmappable gaps.

Dispatcher and case tables:

- `page_uni2charset[256]` maps a Unicode high byte to the corresponding `u2c_*` table or `NULL` when no table exists. It references many `u2c_*` arrays defined before this chunk and several arrays defined in this chunk.
- `charset2lower[256]` lowercases only ASCII bytes `A-Z` to `a-z`; bytes `0x80-0xff` map to themselves.
- `charset2upper[256]` uppercases only ASCII bytes `a-z` to `A-Z`; bytes `0x80-0xff` map to themselves.

Callable NLS APIs implemented in this chunk:

- `uni2char(wchar_t uni, unsigned char *out, int boundlen)`: converts a 16-bit Unicode plane-0 code point to either a two-byte CP949 sequence or a one-byte ASCII/control sequence.
- `char2uni(const unsigned char *rawstring, int boundlen, wchar_t *uni)`: converts one or two CP949 bytes to a 16-bit Unicode code point.
- `table`: a `struct nls_table` with charset `"cp949"`, alias `"euc-kr"`, the conversion callbacks, and the byte case maps.
- `init_nls_cp949()` and `exit_nls_cp949()`: module entry/exit hooks registering and unregistering `table`.
- Module metadata: `MODULE_DESCRIPTION`, dual BSD/GPL license, and `MODULE_ALIAS_NLS(euc-kr)`.

## Control Flow

`uni2char` flow:

1. Rejects `boundlen <= 0` with `-ENAMETOOLONG`.
2. Splits the `wchar_t` into `ch = high byte` and `cl = low byte`.
3. Looks up `page_uni2charset[ch]`.
4. If a page table exists, requires at least two output bytes, copies `table[cl * 2]` and `table[cl * 2 + 1]` into `out[0..1]`, rejects the all-zero pair as `-EINVAL`, and returns `2`.
5. If no page table exists but `ch == 0` and `cl != 0`, emits the low byte as a single-byte character and returns `1`.
6. Otherwise returns `-EINVAL`.

`char2uni` flow:

1. Rejects `boundlen <= 0` with `-ENAMETOOLONG`.
2. If only one byte is available, directly returns that byte as Unicode and consumes one byte.
3. With at least two bytes, reads `ch = rawstring[0]` and `cl = rawstring[1]`.
4. Looks up `page_charset2uni[ch]`, which is defined earlier in the file.
5. If a lead-byte page exists and `cl` is nonzero, converts through `charset2uni[cl]`, rejects `0x0000` as `-EINVAL`, and returns `2`.
6. Otherwise treats `ch` as a single-byte character, stores it in `*uni`, and returns `1`.

Module flow:

1. `module_init(init_nls_cp949)` calls `register_nls(&table)` when the module is loaded.
2. `module_exit(exit_nls_cp949)` calls `unregister_nls(&table)` when unloaded.
3. Filesystems and NLS callers obtain this table through the shared NLS registry by charset or alias and invoke the callback pointers in `struct nls_table`.

## State And Data Effects

The mapping arrays and case tables are static read-only data. They do not mutate runtime state.

The only global mutable state touched by this chunk is the kernel NLS registry outside this file. `register_nls(&table)` inserts the local table into the registry, and `unregister_nls(&table)` removes it. After registration, filesystem code using NLS conversion may call `table.uni2char`, `table.char2uni`, `table.charset2lower`, or `table.charset2upper`.

The conversion functions write only through caller-provided output pointers:

- `uni2char` writes one or two bytes to `out` only after the output length check passes for that path.
- `char2uni` writes one `wchar_t` to `*uni` after validating the input length is positive.

The zero pair `0x00,0x00` is the reverse-table sentinel for "unmappable Unicode code point" in `uni2char`. The forward table sentinel is `0x0000` in `page_charset2uni` pages outside this chunk.

## Dependencies

- `include/linux/nls.h` defines `wchar_t`, `struct nls_table`, callback signatures, `register_nls`, `unregister_nls`, and `MODULE_ALIAS_NLS`.
- `include/linux/errno.h` provides `-ENAMETOOLONG` and `-EINVAL`.
- `include/linux/module.h` provides module registration and metadata macros.
- Earlier chunks of `nls_cp949.c` define `page_charset2uni`, all `c2u_*` forward mapping pages, and many `u2c_*` reverse mapping pages referenced by `page_uni2charset`.
- The generated Microsoft CP949 mapping data noted in the file header is the semantic source for the table contents.
- Runtime consumers are generic Linux NLS users, especially filesystem name-conversion paths that call `nls_table->uni2char`, `nls_table->char2uni`, `nls_tolower`, and `nls_toupper`.

## Risks And Invariants

- Table indexing depends on each `u2c_*` entry storing exactly two bytes per low-byte Unicode value. Any missing or extra initializer shifts subsequent mappings.
- The chunk starts mid-table. `u2c_C6` cannot be validated from this chunk alone because offsets `0x00-0x93` and the declaration are outside the requested range.
- `page_uni2charset` is the central reverse lookup map. A missing pointer makes an entire Unicode high-byte page unencodable except for ASCII fallback; a wrong pointer silently encodes code points through the wrong table.
- Sparse tables rely on C zero-fill plus the all-zero-pair rejection in `uni2char`. Adding explicit nonzero pairs in omitted regions changes which Unicode code points are considered representable.
- `uni2char` requires two output bytes for any non-ASCII mapped Unicode value and returns `-ENAMETOOLONG` before writing if `boundlen <= 1`.
- `uni2char` intentionally does not encode Unicode NUL through the ASCII fallback because it requires `cl != 0`; `nls_nullsize()` in `nls.h` therefore falls back to a one-byte null terminator if this callback returns an error for `uni == 0`.
- `char2uni` treats a single available byte as a valid single-byte character even if it could be a CP949 lead byte. Multi-byte callers must pass enough remaining bytes to distinguish valid double-byte sequences from fallback single-byte handling.
- `char2uni` accepts a zero second byte as fallback to single-byte `ch` because the double-byte branch requires `cl` to be nonzero.
- Case conversion is ASCII-only. Korean, fullwidth, and other high-bit CP949 bytes are left unchanged, which is consistent with these byte tables but limits case-insensitive comparison to ASCII letters.

## Unresolved Cross-Chunk References

- The beginning of `u2c_C6` is before line 12444, so the full Unicode page `0xc6` reverse mapping is split across chunks.
- `page_uni2charset` references `u2c_01` through `u2c_C6` and other earlier tables not defined in this chunk.
- `char2uni` depends on `page_charset2uni` and the `c2u_*` forward mapping tables defined earlier; this chunk only contains the use site.
- The include directives and generated-table provenance comment are outside this chunk, although they define the file-level context and required headers.
- The NLS registry implementation in `fs/nls/nls_base.c` owns duplicate-name checks, module ownership, and lookup behavior for `register_nls`, `unregister_nls`, and `load_nls`.
- Concrete filesystem call paths are outside this chunk; this report can identify callback contracts but not every mount option or pathname conversion path that may select `"cp949"` or `"euc-kr"`.

