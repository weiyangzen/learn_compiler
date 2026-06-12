# Research: sources/llvm-project/libcxx/src/include/ryu/d2fixed_full_table.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_09848364e52b_0001: lines 1-3532
- chunk_99bb6e1ea432_0002: lines 3533-4451

## Synthesized Findings

### chunk_09848364e52b_0001 lines 1-3532

# Chunk Research: chunk_09848364e52b_0001

Source path: `sources/llvm-project/libcxx/src/include/ryu/d2fixed_full_table.h`
Line range: 1-3532

## Scope

This chunk covers the beginning and most of the generated lookup data header used by libc++'s Ryu fixed-format double conversion implementation. It contains licensing text, the include guard, the disabled-formatting marker, the `<__config>` include, entry into the libc++ `std` namespace, one complete positive-exponent power-of-10 lookup table family, and the beginning of a larger negative-exponent/fractional lookup table family.

The first table family is complete in this chunk:

- `__TABLE_SIZE = 64`
- `__POW10_OFFSET[64]`
- `__POW10_SPLIT[1224][3]`

The second table family begins and is not complete within this range:

- `__TABLE_SIZE_2 = 69`
- `__ADDITIONAL_BITS_2 = 120`
- `__POW10_OFFSET_2[69]`
- `__MIN_BLOCK_2[69]`
- `__POW10_SPLIT_2[3133][3]`, visible only from line 1311 through line 3532 in this chunk

The line range ends in the middle of the `__POW10_SPLIT_2` initializer. The closing rows, namespace exit, clang-format restoration, and include-guard close are outside this chunk.

## APIs And Data Contract

This header exposes inline `constexpr` data in namespace `std` for internal libc++ source use. There are no functions or classes in this chunk. The visible API surface is compile-time lookup data:

- `__TABLE_SIZE` defines the number of offset entries for the first power table.
- `__POW10_OFFSET` maps a coarse binary exponent index to the starting row in `__POW10_SPLIT`.
- `__POW10_SPLIT` stores 1224 rows of three `uint64_t` limbs. Each row is passed as a `const uint64_t*` multiplier to Ryu's fixed-format digit extraction path.
- `__TABLE_SIZE_2` defines the number of entries in the second offset/min-block tables. Its final entry acts as a sentinel for `__POW10_OFFSET_2[idx + 1]` bounds checks.
- `__ADDITIONAL_BITS_2` is the additional shift budget used for the second table family.
- `__POW10_OFFSET_2` maps a negative-exponent bucket to the starting row in `__POW10_SPLIT_2`; the last value is `3133`, matching the declared row count and enabling end-bound checks.
- `__MIN_BLOCK_2` maps the same bucket to the first nonzero 9-digit fractional block, allowing callers to fill leading fractional blocks with zeroes before consulting `__POW10_SPLIT_2`.
- `__POW10_SPLIT_2` stores the second family of three-limb multipliers. This chunk shows only its prefix.

The consumers in `sources/llvm-project/libcxx/src/ryu/d2fixed.cpp` treat each `uint64_t[3]` row as a 192-bit fixed-point multiplier. The rows are not self-describing; correctness depends on exact agreement among the offsets, row counts, exponent bucket formulas, and shift constants in the consumer code.

## Control Flow

There is no local runtime control flow in this header. Runtime control flow is table-driven in `d2fixed.cpp` after this header is included.

For nonnegative or not-too-negative binary exponents, `__d2fixed_buffered_n` and `__d2exp_buffered_n` compute:

- `idx = e2 < 0 ? 0 : __indexForExponent(e2)`, where `__indexForExponent(e) = (e + 15) / 16`.
- `p10bits = __pow10BitsForIndex(idx)`, where the first family uses `16 * idx + __POW10_ADDITIONAL_BITS`.
- `len = __lengthForIndex(idx)`, then iterate backward through `__POW10_SPLIT[__POW10_OFFSET[idx] + i]`.
- Each row is passed to `__mulShift_mod1e9(m2 << 8, row, j + 8)` to produce one base-1e9 digit block.

For negative binary exponents, the same conversion functions compute:

- `idx = -e2 / 16`.
- `j = __ADDITIONAL_BITS_2 + (-e2 - 16 * idx)`.
- `p = __POW10_OFFSET_2[idx] + block_index - __MIN_BLOCK_2[idx]`.
- If `p >= __POW10_OFFSET_2[idx + 1]`, remaining digit blocks are zero; otherwise `__POW10_SPLIT_2[p]` feeds `__mulShift_mod1e9`.

The table data therefore controls which 9-digit decimal blocks are emitted, skipped, rounded, or filled with zeroes. The control decisions live in `d2fixed.cpp`; this chunk supplies the exact multipliers and block boundaries.

## State And Semantics

All state in this chunk is immutable compile-time data. The `inline constexpr` declarations allow inclusion without separate storage definitions while still giving internal conversion code addressable arrays.

The first table family appears to support integer-side or exponent-side conversion for double values whose effective binary exponent is at least `-52`. It is indexed by 16-exponent buckets, with row counts derived by `__lengthForIndex`. `__POW10_OFFSET` gives starting offsets but does not include a sentinel; the caller relies on `__lengthForIndex(idx)` to know how many rows are valid for a bucket.

The second table family supports fractional digits for negative exponents. It is also bucketed in groups of 16 binary-exponent values. Unlike the first family, `__POW10_OFFSET_2` includes a sentinel final offset (`3133`) because the caller compares `p` with `__POW10_OFFSET_2[idx + 1]`. `__MIN_BLOCK_2` compresses the table by omitting leading all-zero 9-digit blocks; callers use it both to zero-fill skipped fractional blocks and to subtract the correct base before indexing `__POW10_SPLIT_2`.

The numeric row values are generated constants, not hand-authored algorithm logic. Their semantic unit is a three-limb multiplier compatible with `__mulShift_mod1e9`, which multiplies by the double mantissa, shifts by a bounded amount, and returns a digit block modulo `1e9`.

## Dependencies

This chunk directly depends on:

- `<__config>` for `_LIBCPP_BEGIN_NAMESPACE_STD` and libc++ configuration macros.
- The surrounding file tail, outside this chunk, for `_LIBCPP_END_NAMESPACE_STD`, `clang-format on`, and the include-guard close.
- Standard integer typedefs made available in this libc++ source context, especially `uint16_t`, `uint8_t`, and `uint64_t`.

Known consumers and algorithm dependencies are in `sources/llvm-project/libcxx/src/ryu/d2fixed.cpp`:

- `#include "include/ryu/d2fixed_full_table.h"` imports this data.
- `__mulShift_mod1e9` consumes the three-limb table rows and asserts the shift `j` is in the expected range.
- `__d2fixed_buffered_n` uses both table families for fixed notation.
- `__d2exp_buffered_n` uses both table families for exponential notation.
- Helper formulas `__indexForExponent`, `__pow10BitsForIndex`, and `__lengthForIndex` must remain consistent with the first table family's offsets and row count.

This table is also part of the libc++ source list in `sources/llvm-project/libcxx/src/CMakeLists.txt`, so build-system packaging expects it to remain at this path.

## Risks And Invariants

- The file is generated-style numeric data. A single wrong literal can produce incorrect decimal text for only a narrow range of double values, making defects hard to diagnose without exhaustive conversion tests.
- `__POW10_SPLIT` is declared with exactly 1224 rows. The final first-family offset is `1188`; the remaining valid row count is supplied by `__lengthForIndex`, not by a sentinel offset. Any change to `__lengthForIndex`, `__POW10_OFFSET`, or the row count must be coordinated.
- `__POW10_OFFSET_2` has 69 entries and is indexed with `idx + 1`; the valid runtime `idx` range must not exceed the second-to-last entry. This matches double negative exponents as used by `d2fixed.cpp`, but the safety is not asserted in this header.
- `__MIN_BLOCK_2` must align with `__POW10_OFFSET_2` bucket-for-bucket. If a min block is too small or too large, callers will either index the wrong multiplier or emit the wrong number of leading zero fractional blocks.
- `__ADDITIONAL_BITS_2` must keep the shifts passed to `__mulShift_mod1e9` in that function's asserted range. The first table family has a separate `__POW10_ADDITIONAL_BITS = 120` constant in `d2fixed.cpp`, creating a cross-file invariant.
- The header disables clang-format because preserving generated table layout matters for minimal diffs. Reformatting would be noisy and may obscure data-only changes during review.
- This chunk ends before the second table initializer closes. A chunk-local syntax check of lines 1-3532 alone would fail because the array definition is intentionally incomplete in this slice.
- The constants use unsigned integer literals with `u` suffixes. Values larger than 32 bits are accepted by type context as `uint64_t`; changing declarations or literal forms could introduce portability warnings or truncation risks.

## Unresolved Cross-Chunk References

- Lines after 3532 are required to complete `__POW10_SPLIT_2[3133][3]`. This chunk includes only the first 2221 rows of that initializer.
- The namespace close, `clang-format on`, and include-guard close are outside the requested range.
- The previous or later merged per-file report must verify that the declared 3133-row `__POW10_SPLIT_2` initializer actually contains exactly 3133 rows and that the final offset sentinel remains synchronized.
- The source or script that generated these Ryu tables is not visible in this chunk, so the mathematical derivation of each row cannot be audited here.
- Runtime rounding behavior is implemented in `d2fixed.cpp` after table lookup. This chunk shows the multiplier data but not the rounding branches that consume the final digit block.


### chunk_99bb6e1ea432_0002 lines 3533-4451

# Chunk Research: chunk_99bb6e1ea432_0002

Source: `sources/llvm-project/libcxx/src/include/ryu/d2fixed_full_table.h`
Line range: 3533-4451

## Scope

This chunk is the final portion of libc++'s Ryu fixed-format double conversion table header. Lines 3533-4444 are initializer rows inside:

```cpp
inline constexpr uint64_t __POW10_SPLIT_2[3133][3]
```

The chunk then closes the table, the `std` namespace macro, clang-format suppression, and the include guard at lines 4445-4451.

Because `__POW10_SPLIT_2` starts its first initializer row at line 1312 and has one row per line, this chunk covers table indices `2221` through `3132` inclusive. That is the tail of the table: the final 912 three-limb multipliers.

## APIs and Data Contracts

The chunk exposes no functions or classes. Its externally relevant API is compile-time data in namespace `std`, made available through inclusion of `include/ryu/d2fixed_full_table.h`.

The active data contract is:

- `__POW10_SPLIT_2` is a fixed-size `uint64_t[3133][3]` table.
- Each row is a three-limb multiplier used by Ryu's fixed/scientific double formatting path for negative binary exponents.
- Rows are addressed indirectly through `__POW10_OFFSET_2[__idx] + block - __MIN_BLOCK_2[__idx]`.
- `__POW10_OFFSET_2` ends with sentinel value `3133`, matching one past the final row closed by this chunk.
- Values are unsigned integer literals with `u` suffix. Although `u` is narrower than `uint64_t`, the large constants are accepted as the first type in the literal candidate list that can represent them, then stored in `uint64_t`.

The line range covers `__POW10_SPLIT_2` indices that overlap offset buckets:

- Tail of bucket `56`: indices `2221..2234`.
- Full buckets `57..66`: indices `2235..3045`.
- Final bucket `67`: indices `3046..3132`.

Bucket `68` in `__POW10_OFFSET_2` is the sentinel, not a data bucket.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is determined by consumers in `sources/llvm-project/libcxx/src/ryu/d2fixed.cpp`.

The fixed-format path `__d2fixed_buffered_n()` reaches `__POW10_SPLIT_2` only when decoded double exponent `__e2 < 0`. It computes:

- `__idx = -__e2 / 16`
- `__i` as a 9-digit fractional block index
- `__j = __ADDITIONAL_BITS_2 + (-__e2 - 16 * __idx)`
- `__p = __POW10_OFFSET_2[__idx] + __i - __MIN_BLOCK_2[__idx]`

If `__p` is in the bucket range, it calls:

```cpp
__mulShift_mod1e9(__m2 << 8, __POW10_SPLIT_2[__p], __j + 8)
```

The scientific-format path in the same source uses the same table for `__e2 < 0`, with a similar `__p` calculation and a bounds check against `__POW10_OFFSET_2[__idx + 1]`. The output of `__mulShift_mod1e9` is a 9-digit decimal block that later flows into digit appending and rounding logic.

## State and Invariants

The table is immutable `inline constexpr` state. It has no dynamic initialization and no mutation.

Important invariants visible from this chunk and adjacent table metadata:

- The table must contain exactly 3133 rows; this chunk supplies the final row at index `3132`.
- The closing `};` at line 4445 terminates the full `__POW10_SPLIT_2` definition.
- The final rows include many leading zero low limbs, which is expected for high-index decimal-block multipliers and must not be normalized or compacted independently.
- The final offset sentinel `__POW10_OFFSET_2[68] == 3133` depends on this chunk ending the array at exactly index `3132`.
- Formatting is intentionally under `// clang-format off`; reformatting would create noisy divergence from upstream-generated table data.

## Dependencies

This chunk depends on declarations earlier in the same file:

- `_LIBCPP_BEGIN_NAMESPACE_STD` and `_LIBCPP_END_NAMESPACE_STD` from `<__config>`.
- `__TABLE_SIZE_2`, `__ADDITIONAL_BITS_2`, `__POW10_OFFSET_2`, and `__MIN_BLOCK_2`.
- The opening declaration of `__POW10_SPLIT_2[3133][3]`.

Runtime consumers depend on:

- `d2fixed.cpp` including this header.
- `__mulShift_mod1e9()` accepting a pointer to three `uint64_t` limbs.
- Ryu helpers such as `__ryu_umul128`, `__mod1e9`, digit table appenders, and `to_chars_result` handling.

Build-system dependency is recorded in `sources/llvm-project/libcxx/src/CMakeLists.txt`, which lists this header as part of the libc++ source support files.

## Risks

The main risk is silent numeric corruption. Any changed row, omitted row, duplicated row, or shifted line in this chunk can cause incorrect decimal digits for specific negative-exponent `double` values, especially high-precision fixed/scientific formatting cases.

Specific risks:

- Off-by-one changes near line 3533 would desynchronize this chunk from the previous chunk's table rows.
- Off-by-one changes near line 4444 would break the `3133` sentinel contract.
- Editing only one limb of a row is hard to detect by syntax checks; it requires conversion tests against known-good outputs or regeneration from the Ryu table generator.
- Removing the final namespace or include-guard closure would make the header fail to compile, but changing data values would still compile.
- The data has no local semantic labels, so reviewers must rely on array index math and upstream provenance.

## Unresolved Cross-Chunk References

This chunk starts in the middle of `__POW10_SPLIT_2`; indices `0..2220` and the array declaration are in earlier chunks. The exact generation formula and provenance for these constants are not visible in this chunk.

The metadata arrays `__POW10_OFFSET_2` and `__MIN_BLOCK_2` are outside this range, but they define how the rows in this chunk are sliced by exponent bucket.

The executable rounding, zero-fill, digit appending, and buffer-capacity behavior is in `d2fixed.cpp`, outside this source chunk. This report infers table use from those consumers but does not verify every numeric row against a generator.

