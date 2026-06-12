# Research: sources/linux/fs/nls/nls_cp950.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_b3d02b03a426_0001: lines 1-4047
- chunk_2253e8d7e667_0002: lines 4048-8287
- chunk_4020f457e1c7_0003: lines 8288-9483

## Synthesized Findings

### chunk_b3d02b03a426_0001 lines 1-4047

# Chunk Research: chunk_b3d02b03a426_0001

Source path: `sources/linux/fs/nls/nls_cp950.c`
Line range: 1-4047

## Scope

This chunk is the opening slice of the Linux NLS CP950/Big5 conversion table source. It contains the file banner, Linux/NLS includes, all visible charset-to-Unicode page tables for CP950 lead bytes, the `page_charset2uni` dispatch table, and the beginning of Unicode-to-charset reverse tables.

The range is data-only after the includes. It defines no functions, module registration routines, structs, or executable statements. The chunk ends inside the `u2c_53[512]` initializer at the row for Unicode low-byte range `0xF0-0xF3`; the rest of `u2c_53`, later reverse tables, case-conversion arrays, conversion functions, and module boilerplate are outside this chunk.

## APIs And Data Defined

- Includes: `<linux/module.h>`, `<linux/kernel.h>`, `<linux/string.h>`, `<linux/nls.h>`, and `<linux/errno.h>`. These support the later `nls_table` registration and conversion callbacks outside this chunk.
- `static const wchar_t c2u_XX[256]` tables define CP950 double-byte lead-page mappings from trailing byte to Unicode code point. This chunk defines 87 such tables:
  - Continuous pages `c2u_A1` through `c2u_C6`.
  - No `c2u_C7` or `c2u_C8`; those pages are represented as `NULL` in `page_charset2uni`.
  - Continuous pages `c2u_C9` through `c2u_F9`.
- `static const wchar_t *page_charset2uni[256]` maps the first CP950 byte to one of the `c2u_*` tables. Entries below `0xA1` are `NULL`; entries `0xA1-0xC6`, `0xC9-0xF9` point at the corresponding page tables; entries `0xC7`, `0xC8`, and `0xFA-0xFF` are `NULL`.
- `static const unsigned char u2c_XX[512]` tables begin the reverse Unicode-to-CP950 mapping. This chunk starts 18 reverse tables: `u2c_02`, `u2c_03`, `u2c_20`, `u2c_21`, `u2c_22`, `u2c_23`, `u2c_25`, `u2c_26`, `u2c_30`, `u2c_31`, `u2c_32`, `u2c_33`, `u2c_4E`, `u2c_4F`, `u2c_50`, `u2c_51`, `u2c_52`, and partial `u2c_53`.
- Each `u2c_*[512]` table stores two bytes per Unicode low-byte index: offset `cl * 2` is the CP950 first byte and `cl * 2 + 1` is the second byte. `0x00, 0x00` means unmapped.
- `0x0000` entries in `c2u_*` tables are unmapped byte positions. The generated tables also include compatibility mappings for punctuation, symbols, Greek letters, Bopomofo, box drawing, Euro, CJK ideographs, and CP950 vendor/private extensions.

## Control Flow

There is no direct runtime control flow in this chunk. The visible tables are consumed by conversion functions later in the same file:

1. The later `char2uni()` callback treats single-byte ASCII separately, then uses the first byte of a double-byte sequence as an index into `page_charset2uni`.
2. If the page pointer is non-`NULL`, the second byte indexes the selected `c2u_*` table and returns the Unicode `wchar_t` value when the entry is nonzero.
3. Missing pages, zero table entries, and incomplete byte sequences are handled by the later conversion code with NLS error returns.
4. The later `uni2char()` callback uses `page_uni2charset` and the `u2c_*` tables. The reverse dispatch table itself is outside this chunk, but it will point to the reverse tables that begin here.

The dispatch shape means this chunk controls most successful CP950 double-byte decoding and the early portion of Unicode encoding, but the actual branching and error handling live after this requested range.

## State And Data Effects

- All objects in this chunk are `static const`; they have internal linkage and immutable storage.
- The chunk performs no allocation, locking, I/O, mutation, registration, or reference counting.
- Runtime state affected by consumers is limited to conversion output: callers receive Unicode code points from `c2u_*` tables or CP950 byte pairs from `u2c_*` tables.
- The `page_charset2uni` array is the key state-free index structure for decoding. Its `NULL` entries intentionally reject unsupported lead bytes without needing separate range tests for every gap.
- Table order and dimensions are semantic: `c2u_*[256]` must be indexable by an unsigned trailing byte, and `u2c_*[512]` must preserve two-byte slots for all 256 low-byte values.

## Dependencies

- Depends on Linux kernel type and NLS declarations, especially `wchar_t`, `struct nls_table`, callback signatures, and module registration helpers from the included headers.
- The source is generated from Microsoft CP950/Unicode mapping data, according to the file banner; the generator/source mapping is not present in this chunk.
- Later code in this same file depends on these exact symbol names:
  - `char2uni()` consumes `page_charset2uni` and therefore all referenced `c2u_*` tables.
  - `page_uni2charset` consumes the `u2c_*` tables; its definition starts after this chunk.
  - `uni2char()` consumes `page_uni2charset` and the reverse tables.
  - `struct nls_table table` later binds the conversion callbacks and case tables for module registration.
- External filesystem/NLS users do not reference these static tables directly; they access them through the registered NLS table for CP950/Big5.

## Risks And Invariants

- Generated table fidelity is the main invariant. Any changed code point, byte pair, zero sentinel, or dispatch pointer can silently change filename or text conversion behavior.
- `0x0000` and `0x00, 0x00` are sentinel values, not valid mappings. Accidentally replacing a sentinel with data can accept invalid byte sequences; accidentally replacing data with a sentinel can make valid characters fail conversion.
- Lead-page coverage must match `page_charset2uni`. Adding a `c2u_*` table without wiring it into the dispatch array, or wiring a `NULL`/wrong page pointer, breaks decoding for that lead byte.
- The absent `c2u_C7` and `c2u_C8` tables appear intentional because the dispatch table leaves pages `0xC7` and `0xC8` as `NULL`. A table-completeness checker must not assume every page from `A1` to `F9` exists.
- Reverse tables are dense 512-byte arrays. Off-by-one edits corrupt pairs for subsequent Unicode low bytes because each logical slot spans two initializer bytes.
- The requested range is not a syntactically complete C translation unit: it stops in the middle of `u2c_53`. Chunk-local parsers or compilers must account for the cross-chunk initializer continuation.
- Multiple Unicode values may map to compatibility or vendor CP950 byte pairs, and some mappings may not be round-trip symmetric with the forward tables. Round-trip assumptions need validation against the full generated table.

## Unresolved Cross-Chunk References

- `u2c_53` is incomplete at line 4047; lines after this chunk finish that table before `u2c_54` begins.
- Reverse tables after `u2c_53`, including the rest of Unicode pages used by CP950, are outside this chunk.
- `page_uni2charset[256]`, which wires Unicode high bytes to the `u2c_*` tables, is outside this chunk, so the full encoding coverage cannot be verified here.
- `charset2lower[256]` and `charset2upper[256]` are outside this chunk; case-conversion behavior cannot be assessed from this range.
- `uni2char()`, `char2uni()`, the `nls_table` instance, `module_init`, `module_exit`, `MODULE_DESCRIPTION`, `MODULE_LICENSE`, and `MODULE_ALIAS_NLS(big5)` are all later in the file.
- Full CP950 behavior depends on later error-handling logic and module registration; this chunk supplies lookup data but not the public callback implementation.


### chunk_2253e8d7e667_0002 lines 4048-8287

# Chunk Research: chunk_2253e8d7e667_0002

Source path: `sources/linux/fs/nls/nls_cp950.c`
Line range: 4048-8287

## Scope

This chunk is a static data-table segment of the Linux NLS CP950/Big5 converter. It starts in the final rows of `u2c_53`, contains complete Unicode-to-charset tables `u2c_54` through `u2c_92`, and ends on the declaration line for `u2c_93`.

The tables are generated lookup data, not executable logic. Each `u2c_XX` array is declared as:

```c
static const unsigned char u2c_XX[512]
```

Each array covers one Unicode high-byte page `0xXX`. The low byte of the Unicode code point indexes a two-byte output slot: offset `low * 2` stores the CP950 lead byte, and offset `low * 2 + 1` stores the CP950 trail byte. A pair of `0x00, 0x00` marks an unmapped Unicode code point.

## APIs And Data Defined

No callable APIs are defined in this chunk.

Static data visible in this chunk:

- Tail of `u2c_53`: lines 4048-4051 are the last entries and closing brace for the Unicode `0x53xx` mapping table defined before this chunk.
- Complete tables `u2c_54` through `u2c_92`: lines 4053-8285 define mappings for Unicode pages `0x54xx` through `0x92xx`.
- Start of `u2c_93`: line 8287 declares the next table, but its entries are outside this chunk.

Representative mapping pattern:

- Nonzero pairs such as `0xA6, 0x53` encode a CP950 two-byte character.
- `0x00, 0x00` entries represent invalid or unsupported reverse mappings.
- Comments such as `/* 0x00-0x03 */` describe the covered low-byte positions for groups of four Unicode code points.

## Control Flow

There is no local control flow in this range. Runtime control flow is supplied later by `uni2char()`:

1. Split the input Unicode value into `ch = (uni >> 8) & 0xFF` and `cl = uni & 0xFF`.
2. Load the page table with `page_uni2charset[ch]`.
3. For the tables in this chunk, `page_uni2charset[0x54]` through `page_uni2charset[0x92]` point at `u2c_54` through `u2c_92`.
4. Read two bytes from `table[cl * 2]` and `table[cl * 2 + 1]`.
5. Return `-EINVAL` if both bytes are zero; otherwise emit the two-byte CP950 sequence.

The chunk therefore supplies data for the reverse conversion path only: Unicode to CP950 bytes.

## State

All data in this chunk is `static const`, so it is immutable after compilation and private to this translation unit.

There is no dynamic allocation, mutable global state, locking, reference counting, or per-call state in the chunk. The only stateful effect is binary size and read-only memory footprint from the many 512-byte tables.

## Dependencies

Internal dependencies visible across chunks:

- `page_uni2charset` later in the file indexes these `u2c_XX` tables by Unicode high byte. The complete tables in this chunk are consumed by entries for `0x54` through `0x92`.
- `uni2char()` later in the file depends on every `u2c_XX` table having exactly 512 bytes, because it uses `cl * 2` addressing without per-table length metadata.
- The tail of `u2c_53` depends on the declaration and earlier entries from the previous chunk.
- The `u2c_93` table declaration at line 8287 depends on entries and closing syntax in the next chunk.

External dependencies:

- Kernel NLS registration and conversion callbacks are outside this chunk, but the data ultimately backs the `struct nls_table` for charset `"cp950"` / alias `"big5"`.
- The source comment states the mapping data was automatically generated from Microsoft Unicode code-page data; this chunk relies on that generated table as the authority for mapping correctness.

## Risks

- Boundary-sensitive tables: this chunk starts and ends inside table definitions. Reviewing or regenerating only this range can miss syntax and mapping continuity issues in `u2c_53` and `u2c_93`.
- Positional correctness is critical. A single inserted, removed, or shifted byte would corrupt all following low-byte mappings in that table while still compiling if the initializer size remains accepted.
- `0x00, 0x00` is an invalid sentinel in the later `uni2char()` logic. Any real mapping that should encode to two zero bytes cannot be represented, though CP950 two-byte mappings do not use that byte pair.
- Tables are private and generated, so semantic validation requires cross-checking against the authoritative CP950 mapping source or round-trip tests with the corresponding `c2u_*` tables.
- Because `uni2char()` treats any non-NULL page table as a two-byte mapping page, accidental addition of a page pointer for a malformed table would cause two-byte output for that Unicode high byte.

## Unresolved Cross-Chunk References

- `u2c_53` declaration and most entries are before line 4048.
- `u2c_93` entries and closing brace are after line 8287.
- `page_uni2charset` is outside this chunk and confirms which `u2c_*` arrays are reachable.
- `uni2char()` is outside this chunk and defines the exact lookup, error, and output behavior for these arrays.
- The forward `char2uni()` path and `c2u_*` tables are outside this chunk; consistency between forward and reverse mappings is not verifiable from this slice alone.


### chunk_4020f457e1c7_0003 lines 8288-9483

# Chunk Research: chunk_4020f457e1c7_0003

Source: `sources/linux/fs/nls/nls_cp950.c`  
Line range: 8288-9483

## Scope

This chunk covers the tail of the CP950/Big5 Unicode-to-charset mapping data and the runtime NLS registration glue. It begins one line after the declaration of `u2c_93`, so lines 8288-8353 are the contents and closing brace of `static const unsigned char u2c_93[512]` declared just before this chunk at line 8287. It then defines additional reverse mapping pages `u2c_94` through `u2c_9F`, `u2c_DC`, `u2c_F9`, `u2c_FA`, `u2c_FE`, and `u2c_FF`, wires them into `page_uni2charset`, defines ASCII-only case-folding tables, implements the `uni2char` and `char2uni` callbacks, and registers the `cp950` NLS table with alias `big5`.

## APIs And Entry Points

- `static int uni2char(const wchar_t uni, unsigned char *out, int boundlen)` converts one Unicode code point to one or two CP950 bytes. It is exported to the kernel NLS layer through `table.uni2char`.
- `static int char2uni(const unsigned char *rawstring, int boundlen, wchar_t *uni)` converts one CP950 byte sequence to one Unicode code point. It is exported through `table.char2uni`.
- `static struct nls_table table` declares the NLS charset metadata: `.charset = "cp950"`, `.alias = "big5"`, callback pointers, and case-conversion tables.
- `static int __init init_nls_cp950(void)` calls `register_nls(&table)` during module initialization.
- `static void __exit exit_nls_cp950(void)` calls `unregister_nls(&table)` during module unload.
- `module_init`, `module_exit`, `MODULE_DESCRIPTION`, `MODULE_LICENSE`, and `MODULE_ALIAS_NLS(big5)` provide Linux module integration and lookup aliasing.

## Mapping Data

- `u2c_93` is partially visible in this chunk. Its declaration is outside the requested range, but its entries map Unicode page `0x93xx` low-byte indexes to two-byte CP950 sequences. `0x00, 0x00` pairs mark unmapped Unicode points.
- `u2c_94` through `u2c_9F` provide the same two-byte reverse mapping layout for Unicode pages `0x94xx` through `0x9Fxx`.
- `u2c_DC` is a sparse page with only the first four bytes shown, effectively a mostly empty Unicode page mapping.
- `u2c_F9`, `u2c_FA`, `u2c_FE`, and `u2c_FF` cover compatibility/private/fullwidth-related Unicode pages used by CP950. `u2c_F9` is dense and includes compatibility mappings; `u2c_FA` is short and sparse; `u2c_FE` and `u2c_FF` include punctuation, fullwidth symbols, and ASCII-like fullwidth forms.
- Each `u2c_*[512]` table stores 256 two-byte results. `uni2char` computes `cl * 2` and `cl * 2 + 1`, where `cl` is the low byte of the Unicode code point.
- `page_uni2charset[256]` is the high-byte dispatch table for reverse conversion. It maps selected Unicode high bytes to `u2c_*` pages and leaves unsupported pages as `NULL`.
- `charset2lower[256]` and `charset2upper[256]` only fold ASCII letters. Bytes `0x80` through `0xFF` are identity-mapped, which avoids case folding multibyte CP950 lead/trail bytes.

## Control Flow

`uni2char`:

1. Rejects nonpositive output capacity with `-ENAMETOOLONG`.
2. Splits `uni` into `ch = (uni >> 8) & 0xFF` and `cl = uni & 0xFF`.
3. Looks up `page_uni2charset[ch]`.
4. If a reverse page exists, requires at least two output bytes, copies the two-byte pair at `cl * 2`, rejects `0x00, 0x00` as unmapped with `-EINVAL`, and returns `2`.
5. If no reverse page exists and the Unicode high byte is zero with a nonzero low byte, emits a single ASCII byte and returns `1`.
6. Otherwise returns `-EINVAL`.

`char2uni`:

1. Rejects nonpositive input length with `-ENAMETOOLONG`.
2. If only one byte is available, treats it as a single-byte character, assigns it directly to `*uni`, and returns `1`.
3. Reads `ch = rawstring[0]` and `cl = rawstring[1]`.
4. Dispatches through `page_charset2uni[ch]`, which is defined earlier in the file.
5. If the lead-byte page exists and `cl` is nonzero, reads `charset2uni[cl]`, rejects `0x0000` as unmapped with `-EINVAL`, and returns `2`.
6. Otherwise treats `ch` as a single-byte character, writes it to `*uni`, and returns `1`.

Module flow is minimal: initialization registers the static `table`, and exit unregisters the same object.

## State And Dependencies

- All mapping and case tables in this chunk are `static const`, except `table`, which is a static `struct nls_table` containing pointers to the callbacks and tables.
- The chunk depends on earlier file definitions for `page_charset2uni` and all `c2u_*` charset-to-Unicode tables used by `char2uni`.
- `page_uni2charset` references many `u2c_*` tables defined before this chunk (`u2c_02`, `u2c_03`, `u2c_20` through `u2c_92`) and the tables defined in this chunk (`u2c_93` through `u2c_FF` selected pages).
- Kernel dependencies come from earlier includes: `wchar_t`, `struct nls_table`, `register_nls`, `unregister_nls`, `module_init`, `module_exit`, error codes such as `-EINVAL` and `-ENAMETOOLONG`, and module metadata macros.

## Risks And Edge Cases

- The requested line range starts inside `u2c_93`, so a reader of only this chunk cannot see the table declaration. Any merged report should connect line 8288 back to line 8287.
- `uni2char` only considers the low 16 bits of `wchar_t`; code points above `0xFFFF` are truncated by the `ch`/`cl` split and may incorrectly probe a BMP page rather than being rejected explicitly.
- Unicode `U+0000` is not encoded by the ASCII fallback because it requires `cl` to be nonzero; zero maps to `-EINVAL` unless a page table entry handles it, which this file does not appear to do for high byte zero.
- `char2uni` treats any one-byte input as valid direct Unicode, including bytes that could be CP950 lead bytes if more input were available. This is conventional for bounded NLS callbacks but can defer malformed/truncated multibyte detection to callers.
- For two-byte input, if `rawstring[0]` is not a known CP950 lead byte or `rawstring[1]` is zero, `char2uni` falls back to single-byte output for `rawstring[0]` instead of rejecting the pair.
- The mapping tables use `0x00, 0x00` and `0x0000` sentinels, so a legitimate mapping to NUL cannot be represented.
- Several Unicode compatibility mappings in pages `0xF9xx`, `0xFAxx`, `0xFExx`, and `0xFFxx` can be duplicate or compatibility-equivalent to mappings elsewhere. Round-trip behavior depends on the generated table choices across both directions.

## Unresolved Cross-Chunk References

- Declaration and first context for `u2c_93` are outside this chunk at line 8287.
- `page_charset2uni` and all `c2u_*` forward mapping pages used by `char2uni` are outside this chunk.
- Earlier reverse pages referenced by `page_uni2charset` (`u2c_02` through `u2c_92`) are outside this chunk, so full Unicode-to-CP950 coverage cannot be assessed here alone.
- The generated-source provenance comment and include list are outside this chunk but explain that the tables were automatically generated from Microsoft charset data and provide the Linux API dependencies.

