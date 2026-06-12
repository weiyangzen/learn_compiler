# Research: sources/gcc/libstdc++-v3/src/c++17/ryu/d2fixed_full_table.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_1a7699d122e4_0001: lines 1-3525
- chunk_4e9869c5ec78_0002: lines 3526-4419

## Synthesized Findings

### chunk_1a7699d122e4_0001 lines 1-3525

# Chunk Research: chunk_1a7699d122e4_0001

Source path: `sources/gcc/libstdc++-v3/src/c++17/ryu/d2fixed_full_table.h`
Line range: 1-3525

## Scope

This chunk is the prefix of GCC libstdc++'s vendored Ryu fixed-format double conversion table header. It contains licensing text, an include guard, preprocessor constants, and generated lookup-table data used by `ryu/d2fixed.c` when formatting binary64 values with fixed or scientific precision.

The source file has 4,419 total lines. This chunk covers:

- Lines 1-18: copyright/license notice and `RYU_D2FIXED_FULL_TABLE_H` guard open.
- Lines 21-31: `TABLE_SIZE` and the full `POW10_OFFSET` table for the first fixed-format multiplier table.
- Lines 33-1258: the complete `POW10_SPLIT[1224][3]` table.
- Lines 1260-1281: `TABLE_SIZE_2`, `ADDITIONAL_BITS_2`, the full `POW10_OFFSET_2` table, and the full `MIN_BLOCK_2` table.
- Lines 1283-3525: the first 2,242 entries of `POW10_SPLIT_2[3133][3]`.

This chunk ends in the middle of the `POW10_SPLIT_2` initializer. It does not include the closing brace/semicolon for `POW10_SPLIT_2` or the final include-guard `#endif`.

## APIs And Interfaces

The chunk defines data and macros, not callable functions.

Visible preprocessor constants:

- `TABLE_SIZE 64`: number of primary 16-exponent buckets for integer-side fixed conversion. Used as the declared length of `POW10_OFFSET`.
- `TABLE_SIZE_2 69`: number of secondary fractional-side offset/min-block entries, including the terminal offset sentinel needed by lookups of `POW10_OFFSET_2[idx + 1]`.
- `ADDITIONAL_BITS_2 120`: shift-bias constant used by the fractional-side path in `d2fixed.c`.

Visible static data:

- `static const uint16_t POW10_OFFSET[TABLE_SIZE]`: bucket-to-start-index table for `POW10_SPLIT`. Its last value is `1188`; with `POW10_SPLIT` length `1224`, the final bucket has 36 multiplier rows available.
- `static const uint64_t POW10_SPLIT[1224][3]`: complete table of 192-bit split multipliers represented as three 64-bit limbs. `d2fixed.c` passes each selected row to `mulShift_mod1e9(...)` to compute one 9-decimal-digit block.
- `static const uint16_t POW10_OFFSET_2[TABLE_SIZE_2]`: bucket-to-start-index table for `POW10_SPLIT_2`. The final element is `3133`, matching the declared row count and serving as an exclusive upper bound.
- `static const uint8_t MIN_BLOCK_2[TABLE_SIZE_2]`: per-bucket starting fractional 9-digit block. This allows the formatter to skip leading all-zero fractional blocks with `memset` before reading multiplier rows.
- `static const uint64_t POW10_SPLIT_2[3133][3]`: secondary fractional-side multiplier table. This chunk contains rows 0 through 2241 by position, but not rows 2242 through 3132 or the table terminator.

The arrays have internal linkage because they are `static const` in a header. In libstdc++ they are included inside an anonymous namespace and nested `ryu` namespace in `floating_to_chars.cc`, so the effective symbols are translation-unit local implementation details.

The header depends on `uint8_t`, `uint16_t`, and `uint64_t` being declared before inclusion. In the visible GCC consumer, `floating_to_chars.cc` includes `<stdint.h>` before including this header.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is data-driven through `d2fixed.c`.

The integer-side fixed path in `d2fixed_buffered_n` and `d2exp_buffered_n` uses the first table group:

1. Decode the input double into `m2 * 2^e2`.
2. For `e2 >= -52`, compute `idx = e2 < 0 ? 0 : indexForExponent(e2)`, where `indexForExponent(e)` is `(e + 15) / 16`.
3. Compute `p10bits = 16 * idx + POW10_ADDITIONAL_BITS`, with `POW10_ADDITIONAL_BITS` defined in `d2fixed.c`.
4. Compute `len = lengthForIndex(idx)`, which is the number of 9-digit blocks to generate for that exponent bucket.
5. Iterate from the most significant block down to zero and read `POW10_SPLIT[POW10_OFFSET[idx] + i]`.
6. Call `mulShift_mod1e9(m2 << 8, selected_multiplier, j + 8)` to get a base-1e9 digit block.

The fractional fixed path uses the second table group:

1. For `e2 < 0`, compute `idx = -e2 / 16`.
2. Use `MIN_BLOCK_2[idx]` to decide how many leading fractional 9-digit blocks are known to be zero and can be emitted without multiplication.
3. For each needed block `i`, compute `p = POW10_OFFSET_2[idx] + i - MIN_BLOCK_2[idx]`.
4. If `p >= POW10_OFFSET_2[idx + 1]`, the remaining fractional digits are zero.
5. Otherwise read `POW10_SPLIT_2[p]` and call `mulShift_mod1e9(m2 << 8, POW10_SPLIT_2[p], ADDITIONAL_BITS_2 + (-e2 - 16 * idx) + 8)`.

The chunk's table sizes and offsets are therefore part of the bounds contract for those loops. The final `POW10_OFFSET_2` element is required for the `idx + 1` exclusive-bound check.

## State And Data

All visible state is immutable lookup data. There are no local variables, mutable globals, or side effects in the header itself.

The values are generated numeric constants with `u` suffixes. Each multiplier row is a three-limb little-to-high split used as a 192-bit factor by `mulShift_mod1e9`. The generated rows include many high-limb zero cases at bucket boundaries; these are normal table data, not special control markers.

The first table group is complete in this chunk:

- `POW10_OFFSET` has 64 entries.
- `POW10_SPLIT` has all 1,224 declared rows.
- The table closes at line 1258.

The second table group is only partially present:

- `POW10_OFFSET_2` has 69 entries and includes the terminal `3133` bound.
- `MIN_BLOCK_2` has 69 entries.
- `POW10_SPLIT_2` begins at line 1283.
- Lines 1284-3525 provide 2,242 initializer rows, corresponding to positional rows 0-2241.
- Lines 3526-4416 are required to complete the remaining 891 rows, corresponding to rows 2242-3132.

## Dependencies

Immediate source dependencies:

- `sources/gcc/libstdc++-v3/src/c++17/floating_to_chars.cc` includes `<stdint.h>`, opens an internal `ryu` namespace, includes `ryu/d2fixed_full_table.h`, then includes `ryu/d2fixed.c`.
- `sources/gcc/libstdc++-v3/src/c++17/ryu/d2fixed.c` consumes `POW10_OFFSET`, `POW10_SPLIT`, `POW10_OFFSET_2`, `MIN_BLOCK_2`, and `POW10_SPLIT_2`.
- `d2fixed.c` also supplies the multiplication machinery (`mulShift_mod1e9`), exponent bucket helpers (`indexForExponent`, `pow10BitsForIndex`, `lengthForIndex`), and `POW10_ADDITIONAL_BITS`.

Wider conversion dependencies:

- `floating_to_chars.cc` uses Ryu for `std::to_chars` floating-point formatting when the platform has IEEE binary32/binary64 floats and `__SIZE_WIDTH__ >= 32`.
- A nearby preprocessor comment states that this implementation assumes `uint64_t POW10_SPLIT_2[3133][3]` is valid. That makes the second table's declared row count a build-time and runtime contract, not incidental generated data.
- `d2fixed.c` depends on `common.h`, `digit_table.h`, and `d2s_intrinsics.h` for decimal-length helpers, digit emission helpers, assertions, 128-bit or emulated multiplication support, and modulo operations.

## Risks

The main risk is table integrity. These constants encode exact powers/scales needed for correctly rounded decimal output. Any changed limb, shifted row, missing row, wrong offset, or mismatch between offset arrays and multiplier arrays can silently produce incorrect decimal strings for narrow exponent/precision regions.

Bounds safety depends on coordinated table dimensions:

- `POW10_OFFSET[idx] + i` must remain within `POW10_SPLIT[1224]` for every `idx` and `lengthForIndex(idx)` combination used by `d2fixed.c`.
- `POW10_OFFSET_2[idx + 1]` requires a valid terminal offset. Removing or resizing `POW10_OFFSET_2` without updating `TABLE_SIZE_2` and users can produce out-of-bounds reads.
- `POW10_OFFSET_2`'s final value must continue to equal the `POW10_SPLIT_2` row count.

The chunk boundary itself is a merge risk. Line 3525 is a valid initializer row with a trailing comma, but it is not the end of the array. A per-file report or automated merge that treats this chunk as complete would produce an unterminated `POW10_SPLIT_2` declaration and omit 891 required rows.

The data is vendored/generated Ryu material under Apache-2.0 or Boost-1.0 terms. Manual edits can complicate provenance and should be avoided unless regenerated or checked against the upstream Ryu table-generation process.

Because the arrays are `static const` in a header, including this file from multiple translation units would duplicate the table data in each translation unit. In the visible libstdc++ use this is intentionally constrained to `floating_to_chars.cc`.

## Unresolved Cross-Chunk References

Lines 3526-4419 are outside this chunk and must be researched by the following chunk for the rest of `POW10_SPLIT_2`, its closing `};`, and the final `#endif`.

The exact generator for `d2fixed_full_table.h` is not visible in this chunk. Validation of individual numeric constants requires either the upstream Ryu generator/source history or cross-checking against known-good table contents.

The semantic meaning of each multiplier row is only partially inferable from this header. The full interpretation depends on `d2fixed.c`'s `mulShift_mod1e9`, rounding logic, and the fixed/scientific formatting call sites in `floating_to_chars.cc`.

The maximum reachable `idx` values for both table groups depend on binary64 exponent decoding in `d2fixed.c`; this chunk exposes the table bounds but not the full proof that all double exponents map inside them.


### chunk_4e9869c5ec78_0002 lines 3526-4419

# Chunk Research: chunk_4e9869c5ec78_0002

Source path: `sources/gcc/libstdc++-v3/src/c++17/ryu/d2fixed_full_table.h`  
Line range: 3526-4419

## Scope And Purpose

This chunk is the final portion of the generated Ryu `d2fixed` full power-of-10 lookup table. It consists almost entirely of initializer rows for `POW10_SPLIT_2`, followed by the closing `};` for that array and the closing `#endif // RYU_D2FIXED_FULL_TABLE_H` include guard.

The visible rows are `uint64_t[3]` triples. Because `POW10_SPLIT_2` begins at line 1283 and its first element is on line 1284, this line range covers table indices 2242 through 3132, then the array terminator. The table has 3133 rows total, so this chunk contains the tail of the array.

## APIs And Entry Points

No functions, classes, macros, or callable APIs are declared in this line range. The chunk contributes data to the earlier declaration:

- `static const uint64_t POW10_SPLIT_2[3133][3]`

The public surface of this chunk is therefore the availability and correctness of the final `POW10_SPLIT_2` entries and the proper closure of the header guard. Consumers do not name these rows directly; they compute indices through:

- `POW10_OFFSET_2[idx]`
- `MIN_BLOCK_2[idx]`
- `POW10_OFFSET_2[idx] + i - MIN_BLOCK_2[idx]`

The visible consumer in `sources/gcc/libstdc++-v3/src/c++17/ryu/d2fixed.c` passes selected rows to `mulShift_mod1e9(m2 << 8, POW10_SPLIT_2[p], j + 8)` while printing fixed or exponential decimal forms for binary doubles with negative binary exponents.

## Control Flow

There is no executable control flow inside this chunk. Its effect is compile-time initialization of static constant data.

Runtime control flow involving this data occurs in `d2fixed.c`:

- For fixed-format output with `e2 < 0`, the code computes `idx = -e2 / 16`, skips known leading zero blocks using `MIN_BLOCK_2[idx]`, computes `p = POW10_OFFSET_2[idx] + i - MIN_BLOCK_2[idx]`, and reads `POW10_SPLIT_2[p]` if `p < POW10_OFFSET_2[idx + 1]`.
- For exponential-format output, similar logic starts at `MIN_BLOCK_2[idx]` and reads `POW10_SPLIT_2[p]` until enough decimal digits are available or the next offset sentinel is reached.
- If `p` reaches `POW10_OFFSET_2[idx + 1]`, the consumer treats remaining blocks as zero rather than reading past the current table segment.

Within the offset layout, this chunk starts in the segment beginning at `POW10_OFFSET_2[57] == 2235` and extends through the final real segment ending just before the sentinel `POW10_OFFSET_2[68] == 3133`. It therefore includes the tail of one segment plus the remaining high-`idx` segments used for very negative double exponents.

## State And Data Flow

The state in this chunk is immutable static table data:

- Each row has three unsigned 64-bit limbs.
- Rows are ordered contiguously and are addressed only by numeric index.
- Many late rows have a zero low limb or two zero leading limbs, especially near segment boundaries where the precomputed decimal-block multiplier has sparse low/high parts.
- Lines 4408-4416 include the final entries, ending with two rows where the first two limbs are zero.
- Line 4417 closes `POW10_SPLIT_2`; line 4419 closes the include guard.

The data flow is precision-sensitive. `mulShift_mod1e9` treats each row as a multi-limb multiplier, multiplies it by the scaled double mantissa, right-shifts by a table-dependent amount, and extracts a base-1e9 block. A single changed limb, missing row, reordered row, or wrong array length changes decimal output for some fixed/exponential conversions.

## Dependencies

This chunk depends on declarations earlier in the same header:

- `#define TABLE_SIZE_2 69`
- `#define ADDITIONAL_BITS_2 120`
- `POW10_OFFSET_2[TABLE_SIZE_2]`
- `MIN_BLOCK_2[TABLE_SIZE_2]`
- The opening declaration of `POW10_SPLIT_2[3133][3]`

It also depends on translation-unit context for integer typedefs: the header uses `uint16_t`, `uint8_t`, and `uint64_t`, so includers must already have the relevant fixed-width integer types available.

Visible external consumers are in `sources/gcc/libstdc++-v3/src/c++17/ryu/d2fixed.c`, where `POW10_SPLIT_2` is used by `mulShift_mod1e9` during decimal block generation. The exact arithmetic also depends on the Ryu integer-multiplication path selected by configuration macros such as `HAS_UINT128` or `HAS_64_BIT_INTRINSICS`.

## Risks And Edge Cases

- This is generated numeric data, not self-describing code. Reviewers cannot easily validate individual constants by inspection; correctness depends on the generator and table/index invariants.
- The requested range starts in the middle of a `POW10_SPLIT_2` offset segment. Any per-segment reasoning must combine this chunk with preceding rows for the same `idx`.
- The final rows are adjacent to the array terminator. Off-by-one mistakes around `POW10_OFFSET_2[68] == 3133`, the declared row count, or the closing brace would produce either compile errors or out-of-bounds reads in consumers.
- Consumers rely on `p >= POW10_OFFSET_2[idx + 1]` checks before reading. That makes the sentinel offset essential for the highest valid `idx`.
- Since these constants feed decimal formatting, corruption may surface only as rare conversion mismatches for particular small-magnitude doubles or large requested precisions.
- The `u` suffix is used on constants stored into `uint64_t`. The literals exceed 32 bits in many rows; C/C++ literal typing rules must still select a type wide enough. This is standard for these unsuffixed-width decimal literals with `u`, but table regeneration should preserve compiler portability.

## Unresolved Cross-Chunk References

- The declaration and first 2242 rows of `POW10_SPLIT_2` are before line 3526.
- The `POW10_OFFSET_2` and `MIN_BLOCK_2` arrays that define segment boundaries and leading-zero block skips are before this chunk.
- The generation algorithm or source script for these table constants is not visible in this header chunk.
- The arithmetic meaning of each triple is implemented in `mulShift_mod1e9` and related multiplication helpers in `d2fixed.c`, outside this source path.
- The include context that supplies fixed-width integer typedefs is outside this header.

