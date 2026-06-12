# Research: sources/gcc/libgrust/rustc-lib/core/src/unicode/unicode_data.rs

## Purpose
This generated file packages Unicode property membership tables and simple case-conversion tables for `core` character operations. It is the data backend for predicates such as alphabetic, cased, lowercase, uppercase, whitespace, numeric, and grapheme extension, plus one-to-many case mappings.

## Important APIs/data structures
- `UNICODE_VERSION: (u8, u8, u8)` records the embedded Unicode dataset version, here `13.0.0`.
- `bitset_search` performs constant-generic bitset lookups using chunk maps, canonical words, and compact remapping metadata.
- `skip_search` performs range membership checks from prefix-sum encoded runs in `SHORT_OFFSET_RUNS` and `OFFSETS`.
- Property modules such as `alphabetic`, `case_ignorable`, `cased`, `cc`, `grapheme_extend`, `lowercase`, `n`, `uppercase`, and `white_space` each expose `lookup(c: char) -> bool`.
- `conversions::{to_lower,to_upper}` return `[char; 3]`, using `'\0'` as padding for one- or two-code-point mappings.
- Large static tables are the dominant data structures: `SHORT_OFFSET_RUNS`, `OFFSETS`, `BITSET_CHUNKS_MAP`, `BITSET_INDEX_CHUNKS`, `BITSET_CANONICAL`, `BITSET_MAPPING`, `LOWERCASE_TABLE`, and `UPPERCASE_TABLE`.

## Control flow
- Callers enter a property module’s `lookup`.
- `lookup` dispatches either to `skip_search` for sparse run-length encoded properties or `bitset_search` for denser bitset-compressed properties.
- `skip_search` binary-searches the run headers, decodes the relevant segment length and prefix base, then walks offsets until it determines whether the needle lands inside an included interval.
- `bitset_search` computes a bucket, finds the compressed chunk, resolves a canonical or transformed bitset word, and tests the target bit.
- Case conversion first binary-searches the relevant case table; missing entries fall back to `[c, '\0', '\0']`.

## Dependencies
- Uses only core language facilities and primitive operations on `char`, `u32`, arrays, slices, and integer bit operations.
- Generated structure implies an upstream dependency on `src/tools/unicode-table-generator`, but no generator logic is present here.

## Integration points
- `core::char` classification and casing code depends on this module’s property `lookup` functions and conversion tables.
- The tests in `core/tests/char.rs` and `core/tests/ascii.rs` indirectly validate behaviors driven by this data, especially Unicode-aware case mappings and classification.
- The file is a leaf-style data provider: consumers query it, but it does not call into higher-level modules.

## Risks
- The file is generated and table-heavy, so manual edits are both discouraged and error-prone.
- Compression helpers rely on subtle bit transforms, rotation/shift flags, and prefix-sum encoding; a generation bug would create broad semantic regressions with little local readability.
- The `[char; 3]` conversion contract depends on `'\0'` sentinels, so downstream code must interpret padding correctly.
- The embedded Unicode version can drift from expectations if other code or tests assume a newer standard.

## Test/build signals
- The banner explicitly marks the file as generated, which is a build provenance signal rather than handwritten logic.
- `core/tests/char.rs` exercises lowercase/uppercase mappings, whitespace, control, numeric, and escape behaviors that depend on these tables.
- `core/tests/ascii.rs` separates ASCII-only behavior from full Unicode behavior, helping expose accidental coupling between ASCII fast paths and these tables.
- No file-local tests exist; validation is entirely indirect through higher-level character tests.
