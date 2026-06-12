# Research: sources/llvm-project/libc/src/__support/ryu_long_double_constants.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_4a6836510903_0001: lines 1-2651
- chunk_ab172d8a7734_0002: lines 2652-5196
- chunk_dffc177f7413_0003: lines 5197-7729
- chunk_c0b1448cb66b_0004: lines 7730-10254
- chunk_25c45d97d6b7_0005: lines 10255-12776
- chunk_1d328b074198_0006: lines 12777-15294
- chunk_36dea9493cfd_0007: lines 15295-17813
- chunk_27ef53986d5f_0008: lines 17814-20327
- chunk_2cba0a9da9d4_0009: lines 20328-22840
- chunk_0d486066d700_0010: lines 22841-25356
- chunk_727479423856_0011: lines 25357-27865
- chunk_9ffcbb5ab2b3_0012: lines 27866-30375
- chunk_bd5a95610fd1_0013: lines 30376-32885
- chunk_ae8059a5733c_0014: lines 32886-35390
- chunk_59f340ae95ab_0015: lines 35391-38097
- chunk_6b3548aca27e_0016: lines 38098-40696
- chunk_a398634776c5_0017: lines 40697-43262
- chunk_5ea245be6da3_0018: lines 43263-45828
- chunk_53346bd06c51_0019: lines 45829-48371
- chunk_0e2f263129ab_0020: lines 48372-50915
- chunk_79596af220c3_0021: lines 50916-53450
- chunk_c75aedaaad14_0022: lines 53451-55994
- chunk_7a3b3594b276_0023: lines 55995-58517
- chunk_6146b141d651_0024: lines 58518-61048
- chunk_d27d5da7c09b_0025: lines 61049-63580
- chunk_812cbbda2573_0026: lines 63581-66101
- chunk_8b3964fa6357_0027: lines 66102-68623
- chunk_3bca902d901a_0028: lines 68624-71146
- chunk_fb78f709bd8b_0029: lines 71147-73669
- chunk_7c8959d631f6_0030: lines 73670-76194
- chunk_8ab9727d2e7f_0031: lines 76195-78717
- chunk_6902cbf969af_0032: lines 78718-81239
- chunk_bac5a76df13b_0033: lines 81240-83750
- chunk_df6a66845bbc_0034: lines 83751-86272
- chunk_ba1a94b88f62_0035: lines 86273-88785
- chunk_e2be7f96ffc2_0036: lines 88786-91309
- chunk_3a7bba7970c7_0037: lines 91310-93821
- chunk_a60ec6554864_0038: lines 93822-96332
- chunk_5b0efb9fe7b1_0039: lines 96333-98854
- chunk_2c11cb68082c_0040: lines 98855-101366
- chunk_aac8cc276227_0041: lines 101367-103877
- chunk_927150c601da_0042: lines 103878-106388
- chunk_a462943eb33b_0043: lines 106389-108900
- chunk_d6e805fef86f_0044: lines 108901-111412
- chunk_59d7a31fc249_0045: lines 111413-113924
- chunk_90613c88442e_0046: lines 113925-116434
- chunk_78af6a586067_0047: lines 116435-118947
- chunk_7c2fe6db676c_0048: lines 118948-120478

## Synthesized Findings

### chunk_4a6836510903_0001 lines 1-2651

# Chunk Research: chunk_4a6836510903_0001

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 1-2651

## Scope

This chunk is the prologue and first data segment of LLVM libc's mega-table constants for Ryu-based `long double` to string conversion. It contains no functions, classes, namespace blocks, or executable branches inside the file itself. Its behavioral role is entirely through compile-time constants consumed by `src/__support/float_to_string.h` when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` includes this header.

## APIs And Declarations

- Header guard: `LLVM_LIBC_SRC___SUPPORT_RYU_LONG_DOUBLE_CONSTANTS_H`.
- Includes:
  - `hdr/stdint_proxy.h` for fixed-width integer types such as `uint32_t`, `uint16_t`, and `uint64_t`.
  - `<stddef.h>` for `size_t`.
- Table sizing constants:
  - `TABLE_SHIFT_CONST = 120`: table-mode shift constant used by `FloatToString` table lookup paths.
  - `IDX_SIZE = 128`: exponent bucket width for this long-double table. This differs from the regular double table's smaller bucket width.
  - `MID_INT_SIZE = 256 + 64`: intermediate integer width used by consumers as `UInt<MID_INT_SIZE>`, matching the five 64-bit limbs in the split tables.
- Positive-exponent offset table:
  - `constexpr uint32_t POW10_OFFSET[]` at lines 20-32.
  - Contains 128 offsets, with the visible range starting at `0` and ending at `35346`.
  - Used by consumers as `POW10_OFFSET[idx] + block_index` to address `POW10_SPLIT`.
- Negative-exponent offset table:
  - `constexpr uint32_t POW10_OFFSET_2[130]` at lines 34-46.
  - Declares 130 slots and provides cumulative offsets for `POW10_SPLIT_2`.
  - Consumers require `idx + 1`, so the final sentinel element is part of the API contract.
- Negative minimum block table:
  - `constexpr uint16_t MIN_BLOCK_2[130]` at lines 48-57.
  - Provides the first meaningful fractional 9-digit block for each negative exponent bucket.
  - Ends with a sentinel-like `0`, matching the 130-slot shape of `POW10_OFFSET_2`.
- Positive split table:
  - `constexpr uint64_t POW10_SPLIT[][5]` starts at line 59.
  - This chunk contains only the opening 2,592 rows, from line 60 through line 2651.
  - Each row has five 64-bit limbs, matching `MID_INT_SIZE == 320`.
  - The declaration remains open at the end of this chunk; its closing brace is outside the requested line range.

All declarations are namespace-scope `constexpr` constants. Because they are non-`extern` constant definitions in a header, they are intended for header inclusion with internal linkage per translation unit rather than as exported library symbols.

## Control Flow

There is no local runtime control flow in this chunk. The effective control flow is in consumers:

- For positive blocks, `FloatToString::get_positive_block` computes `idx = ceil(exponent / IDX_SIZE)` for nonnegative exponents, then loads `POW10_SPLIT[POW10_OFFSET[idx] + block_index]`.
- For negative blocks, `FloatToString::get_negative_block` computes `idx = -exponent / IDX_SIZE`, checks `block_index < MIN_BLOCK_2[idx]`, computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`, checks `p >= POW10_OFFSET_2[idx + 1]`, then loads `POW10_SPLIT_2[p]`.
- The `TABLE_SHIFT_CONST` value is combined with bucket exponent alignment in the consumer before `mul_shift_mod_1e9` extracts a 9-digit block.

This chunk supplies the data for only the positive-table load path and the metadata used by both positive and negative table paths. The negative split-table storage itself is not visible in this range.

## State And Data Model

The chunk is immutable compile-time data. There is no mutable state, initialization side effect, allocation, or teardown.

The visible tables model precomputed powers used by Ryu Printf:

- `POW10_OFFSET` maps positive exponent buckets to contiguous row ranges in `POW10_SPLIT`.
- `POW10_OFFSET_2` maps negative exponent buckets to contiguous row ranges in `POW10_SPLIT_2`.
- `MIN_BLOCK_2` encodes leading zero fractional blocks for negative exponent buckets, allowing the consumer to skip table loads for known-zero blocks.
- `POW10_SPLIT` rows encode 320-bit fixed-width constants as five little-table limbs of `uint64_t` values. Many early rows contain trailing zero limbs because small powers do not occupy the full width.

The chunk starts the positive split table with bucketed row groups. The first rows include small constants and progressively denser five-limb constants. The row sequence continues without a declaration boundary past line 2651, so this chunk cannot independently validate table completeness.

## Dependencies And Integration

- Direct type dependencies come from `hdr/stdint_proxy.h` and `<stddef.h>`.
- The primary consumer is `sources/llvm-project/libc/src/__support/float_to_string.h`, which includes this header only under `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE`.
- The consuming file documents that the mega long-double table is about 5 MB compiled and trades binary size for fast long-double conversion.
- The constants are coupled to:
  - `BlockInt` and `BLOCK_SIZE == 9`, since table rows produce 9-digit decimal blocks.
  - `internal::mul_shift_mod_1e9`, which expects an intermediate table value with enough precision.
  - `UInt<MID_INT_SIZE>`, which must be layout-compatible with five 64-bit table limbs.
  - Long-double formats supported by the specialized `FloatToString<long double>` path when long double is not float64 or double-double and specialization is enabled.

## Risks

- Table/index shape is tightly coupled. A wrong value in `POW10_OFFSET`, `POW10_OFFSET_2`, or `MIN_BLOCK_2` can produce an out-of-range load or silently wrong decimal digits.
- `POW10_OFFSET_2[idx + 1]` depends on the sentinel entry; truncating or regenerating `POW10_OFFSET_2` without preserving the final slot would break boundary checks.
- `MIN_BLOCK_2` arithmetic uses unsigned `size_t` in at least one consumer expression for `is_lowest_block`; if a caller provides a negative block index below `MIN_BLOCK_2[idx]`, subtraction can underflow before comparison. The normal flow appears intended to avoid or tolerate this through surrounding block iteration, but that safety is not proven in this chunk.
- `POW10_SPLIT` is declared with an inferred row count. Compile-time row-count mismatches are not caught by the declaration itself; only consumer indexing and tests would expose inconsistencies.
- The constants are large generated data. Manual edits are high risk because local numeric changes are hard to review and can corrupt rare long-double formatting cases.
- Header-level `constexpr` data avoids external symbol conflicts but can increase per-translation-unit compile work or object contribution depending on optimization and use.

## Unresolved Cross-Chunk References

- `POW10_SPLIT` continues after line 2651 and closes much later in the file; this chunk cannot determine the full row count, final bucket ranges, or whether every `POW10_OFFSET` range is valid.
- `POW10_SPLIT_2` is only referenced by metadata in this chunk. Its declaration and contents begin outside this range.
- The final `#endif` for the header guard is outside this range.
- Correctness depends on `float_to_string.h` iteration bounds and table-mode compile flags, which are external to this source file.
- Any generator or provenance for these constants is not visible in this chunk, so regeneration rules and independent numeric validation remain unresolved.


### chunk_ab172d8a7734_0002 lines 2652-5196

# Chunk Research: chunk_ab172d8a7734_0002

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 2652-5196

## Scope

This chunk is a middle slice of the generated long-double Ryu constants header. It contains data rows only: no declarations, functions, classes, macros, conditionals, or include-guard boundaries start or end inside the requested range.

The visible rows belong to `constexpr uint64_t POW10_SPLIT[][5]`, declared at line 59. The chunk covers 2,545 consecutive initializer rows, corresponding to table row indexes 2592 through 5136 inclusive when counting from the first row at line 60. Each row is a five-limb `uint64_t` constant used by LLVM libc's floating-point to decimal conversion code.

## APIs And Data Defined

The chunk contributes part of the public constant-data surface exported by this header:

- `POW10_SPLIT[][5]`: a compile-time table of split power-of-10 related values used in the table-driven positive-exponent path of Ryu-style formatting for wide floating-point types.
- Each visible initializer has the shape `{limb0, limb1, limb2, limb3, limb4}` and all numeric literals carry a `u` suffix. The array element type is `uint64_t`, so these literals are converted to 64-bit unsigned limbs at compile time.
- The rows are contiguous with preceding and following rows of the same table. The chunk starts at row index 2592 and ends at row index 5136; it does not include the table declaration, opening brace, closing brace, or the later `POW10_SPLIT_2` declaration.

No named API is introduced by this range alone. Consumers address these constants through the enclosing `POW10_SPLIT` symbol and offsets supplied by `POW10_OFFSET`.

## Control Flow

There is no local control flow in this chunk. Runtime behavior appears in consumers that index the table.

The visible consumer path in `sources/llvm-project/libc/src/__support/float_to_string.h` is `FloatToString<T>::get_positive_block`:

1. The constructor stores the explicit floating-point exponent and mantissa, then subtracts the fraction length from the exponent.
2. `get_positive_block(block_index)` handles values with `exponent >= -FRACTION_LEN`.
3. It computes `idx` as zero for negative exponents, otherwise as `ceil(exponent / IDX_SIZE)`, with `IDX_SIZE == 128`.
4. In table mode, it selects `SHIFT_CONST == TABLE_SHIFT_CONST` and loads `val = POW10_SPLIT[POW10_OFFSET[idx] + block_index]`.
5. It computes `shift_amount = SHIFT_CONST + idx * IDX_SIZE - exponent`.
6. It passes the mantissa, selected five-limb table value, and shift amount to `internal::mul_shift_mod_1e9` to produce one 9-digit block.

This chunk therefore participates only when `POW10_OFFSET[idx] + block_index` falls between 2592 and 5136. The line range itself does not show which exponent or block-index combinations land in this interval; that requires the offset table and caller state from other chunks.

## State And Data Effects

The chunk defines immutable compile-time data. It performs no reads, writes, allocation, locking, branching, or mutation.

At runtime, these rows indirectly affect decimal formatting output. A selected row becomes the multiplicative/scaling constant used to extract a base-1e9 digit block from the mantissa. Incorrect data in one row would not corrupt local memory by itself, but it could produce wrong decimal digits for the subset of long-double values whose `idx` and `block_index` select that row.

Important state assumptions visible around this chunk:

- `TABLE_SHIFT_CONST` is 120, so table entries are generated to match a 120-bit table shift in the consumer calculation.
- `MID_INT_SIZE` is 320, matching five 64-bit limbs.
- `POW10_OFFSET` maps the coarse exponent bucket `idx` into a contiguous section of `POW10_SPLIT`.
- `IDX_SIZE` is 128, so each coarse bucket spans 128 binary exponent positions.

## Dependencies

- `hdr/stdint_proxy.h` supplies fixed-width integer types such as `uint64_t`.
- `<stddef.h>` supplies `size_t` for constants declared earlier in the header.
- The surrounding header defines `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, `POW10_OFFSET`, `POW10_OFFSET_2`, `MIN_BLOCK_2`, `POW10_SPLIT`, and `POW10_SPLIT_2`.
- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header and indexes `POW10_SPLIT` in table mode for positive-block conversion.
- The table-driven consumer depends on helper code in `float_to_string.h` and its included support headers, especially `internal::mul_shift_mod_1e9`, `internal::length_for_num`, `FPBits`, and the `UInt<MID_INT_SIZE>` arithmetic type.
- Build selection macros affect whether this table is used. `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`, or no-table style configurations can route conversion through calculated constants instead of `POW10_SPLIT`.

## Risks And Invariants

- Numeric fidelity is the primary invariant. The file is generated-style constant data; a one-digit change in a limb can silently produce incorrect formatted output for a narrow exponent/block region.
- Row ordering is part of the API. `POW10_OFFSET[idx] + block_index` assumes that each row is in its generated position. Inserting, deleting, or reordering rows in this chunk would shift all subsequent lookups.
- Chunk boundaries are not semantic boundaries. The first visible row continues a table section that started at line 59, and the last visible row is followed immediately by more rows from the same table.
- The table shape must remain five `uint64_t` limbs per row because consumers assign entries into `UInt<MID_INT_SIZE>` and use 320-bit arithmetic.
- `POW10_OFFSET` bounds must stay synchronized with the actual `POW10_SPLIT` length. This chunk cannot prove the offset values are correct for all rows.
- Formatting correctness depends on matching `TABLE_SHIFT_CONST`, table generation parameters, `IDX_SIZE`, and the arithmetic in `mul_shift_mod_1e9`. Changing any one independently risks off-by-one digit extraction, bad rounding-adjacent behavior, or missing nonzero digit blocks.
- Literal suffix and type assumptions matter for portability. The rows rely on unsigned integer constants that fit conversion to `uint64_t`; replacing them with signed or narrower expressions could introduce compile-time diagnostics or different values on unusual targets.

## Unresolved Cross-Chunk References

- Lines 1-58 contain the include guard, includes, scalar constants, `POW10_OFFSET`, `POW10_OFFSET_2`, and `MIN_BLOCK_2`; those are needed to interpret how this table slice is indexed.
- Lines 59-2651 contain the `POW10_SPLIT` declaration and earlier rows, including row indexes 0 through 2591.
- Lines 5197-35958 contain the remaining `POW10_SPLIT` rows and the closing brace for the table.
- Lines 35960-120476 define `POW10_SPLIT_2`, the separate table used for negative-block conversion.
- `float_to_string.h` contains the runtime conversion logic, feature-macro alternatives, and bounds behavior for table indexes; the constants chunk alone cannot show all values that select these rows.
- The external generator or source specification for the Ryu long-double tables is not visible in this chunk, so the mathematical derivation of each five-limb row remains cross-file or external knowledge.


### chunk_dffc177f7413_0003 lines 5197-7729

# Chunk Research: chunk_dffc177f7413_0003

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 5197-7729

## Scope

This chunk is a contiguous slice of the generated `constexpr uint64_t POW10_SPLIT[][5]` table used by LLVM libc's Ryu-based long-double formatting path. It contains 2,533 table initializer rows and no declarations, functions, classes, preprocessor conditionals, namespace blocks, comments, or executable statements.

The table itself starts earlier at line 59 and continues far beyond this chunk until line 35958. The requested range begins in the middle of the `POW10_SPLIT` initializer and ends in the middle of the same initializer. Every visible row has the same shape:

```cpp
{uint64_limb_0, uint64_limb_1, uint64_limb_2, uint64_limb_3, uint64_limb_4},
```

The visible rows are five-limb fixed-point/mid-integer constants. The five limbs match `MID_INT_SIZE = 256 + 64`, i.e. `MID_INT_SIZE / 64 == 5`, declared earlier in the file.

## APIs And Data Defined

This chunk does not introduce a standalone API name. It contributes data to the already-open API object:

- `POW10_SPLIT`: a `constexpr uint64_t[][5]` table for positive-exponent power-of-ten split constants in the long-double Ryu table mode.

The associated constants and offset table are outside this chunk:

- `TABLE_SHIFT_CONST = 120` controls the fixed-point shift used with table values.
- `IDX_SIZE = 128` controls coarse exponent grouping.
- `MID_INT_SIZE = 320` controls the width of each table value.
- `POW10_OFFSET[]` maps an exponent-group index to the first `POW10_SPLIT` row for that group.

Using the visible `POW10_OFFSET[]` values and the fact that row zero is at line 60, this chunk covers `POW10_SPLIT` row indices 5137 through 7669. Those rows span the tail of exponent-group index 50 through part of index 61:

- Start: row 5137, equivalent to `POW10_OFFSET[50] + 103`.
- End: row 7669, equivalent to `POW10_OFFSET[61] + 92`.

Those mappings are inferred from nearby declarations, not encoded locally in this chunk.

## Control Flow

There is no control flow inside the requested range. Runtime selection happens in consumers.

In table mode, `FloatToString<T>::get_positive_block` in `sources/llvm-project/libc/src/__support/float_to_string.h` computes:

- `idx` from the binary exponent, rounded up by `IDX_SIZE`.
- `pos_exp = idx * IDX_SIZE`.
- `val = POW10_SPLIT[POW10_OFFSET[idx] + block_index]`.
- `shift_amount = TABLE_SHIFT_CONST + pos_exp - exponent`.

The retrieved `UInt<MID_INT_SIZE>` value is then passed to `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)` to compute a 9-digit decimal block. Therefore this chunk is passive data, but it participates in the positive-block path whenever the computed index and block fall into rows 5137-7669.

## State And Data Effects

The chunk has no direct state effects:

- no memory allocation;
- no mutation;
- no I/O;
- no locks;
- no branches;
- no calls.

Its indirect effect is compile-time and runtime data availability. Because `POW10_SPLIT` is `constexpr` in a header, each translation unit that includes the long-double table can use these constants for constant evaluation or emit/read the table data according to the compiler's linkage and optimization behavior.

The data is part of the "mega long double table" path selected by `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` in `float_to_string.h`. Without that configuration, the regular double-oriented `ryu_constants.h` or no-table calculation paths may be used instead.

## Dependencies

Visible and inferred dependencies:

- `hdr/stdint_proxy.h` provides the libc-local fixed-width integer types used by this header.
- `<stddef.h>` provides `size_t` for table sizing constants.
- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` is defined.
- `UInt<MID_INT_SIZE>` in `float_to_string.h` must be constructible/assignable from a five-element `uint64_t` initializer row.
- `internal::mul_shift_mod_1e9` depends on the limb ordering and width of each row to compute decimal blocks correctly.
- `sources/llvm-project/libc/utils/mathtools/ryu_tablegen.py` is the generator source for these Ryu tables. Its long-double configuration uses `CONSTANT = 120`, `IDX_SIZE = 128`, `MANT_WIDTH = 112`, `EXP_WIDTH = 15`, and `MID_INT_SIZE = 256 + 64`.

The chunk's correctness depends on consistency among the generated rows, `POW10_OFFSET[]`, `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, and the consumer algorithm in `float_to_string.h`.

## Risks And Invariants

- Boundary risk: this range begins and ends inside `POW10_SPLIT`; neither the declaration nor the closing brace is visible in the chunk.
- Offset invariant: `POW10_OFFSET[idx] + block_index` must address the correct generated row. Any inserted, deleted, reordered, or malformed row in this chunk would shift all later rows and corrupt decimal conversion.
- Width invariant: every row must contain exactly five `uint64_t` limbs. A missing or extra limb would break initialization or change the interpreted mid-integer value.
- Numeric invariant: the values are generated constants, not human-derivable local logic. A single wrong literal may compile cleanly while causing incorrect last digits, wrong rounding behavior, or bad block extraction for affected long-double values.
- Configuration risk: this table is very large. Enabling `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` trades binary size for table lookup behavior.
- Header linkage risk: these are namespace-global `constexpr` definitions in a header. The file relies on C++ constexpr/linkage rules and include guards to avoid duplicate-definition problems.
- Portability risk: literals use the `u` suffix while many exceed 32-bit range. They are assigned to `uint64_t` elements, so normal C++ integer-literal typing should select a sufficiently wide unsigned type, but changing the destination type or generator suffixing would be risky.
- Synchronization risk: `ryu_tablegen.py` comments indicate the table is generated. Manual edits to only this chunk without regenerating offsets and companion tables could silently desynchronize the formatter.

## Unresolved Cross-Chunk References

- The file header, include guard, includes, and table-shape constants are before this chunk.
- The start of `POW10_SPLIT` and row indices before 5137 are before this chunk.
- The continuation of `POW10_SPLIT`, its closing brace, and the later `POW10_SPLIT_2` negative-exponent table are after this chunk.
- The exact semantic formula for each five-limb row is in `ryu_tablegen.py` and adjacent table-generation helpers, not visible in this data-only slice.
- Runtime consumers, feature-flag selection, `UInt<MID_INT_SIZE>` conversion behavior, and `mul_shift_mod_1e9` are outside this chunk in `float_to_string.h` and supporting bigint/math utilities.


### chunk_c0b1448cb66b_0004 lines 7730-10254

# Chunk Research: chunk_c0b1448cb66b_0004

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 7730-10254

## Scope

This chunk is a contiguous data-only segment of the generated `constexpr uint64_t POW10_SPLIT[][5]` table used by LLVM libc's Ryu-style long double formatting support. The local range contains 2,525 initializer rows, each with five unsigned integer limbs:

```cpp
{limb0, limb1, limb2, limb3, limb4},
```

The chunk starts at line 7730 with table row index 7670, using zero-based indexing from the first `POW10_SPLIT` row at line 60. It ends at line 10254 with row index 10194. The `POW10_SPLIT` declaration begins earlier at line 59 and continues far beyond this chunk, ending just before `POW10_SPLIT_2` near line 35960.

## APIs And Data Surface

- No functions, classes, macros, templates, or public callable APIs are declared in this line range.
- The chunk contributes rows to the file-scope `constexpr uint64_t POW10_SPLIT[][5]` array declared earlier in the same file.
- Each row is a `MID_INT_SIZE / 64` limb representation. In this long-double constants header, `MID_INT_SIZE` is `256 + 64`, so each table entry has five 64-bit words.
- The table is consumed as `UInt<MID_INT_SIZE>` data by `sources/llvm-project/libc/src/__support/float_to_string.h` when table mode is active, specifically through `val = POW10_SPLIT[POW10_OFFSET[idx] + block_index];` in the positive-exponent block path.
- The row ordering is part of the API contract even though individual rows are unnamed. Callers do not address rows in this chunk directly by source line; they reach them through offsets computed from `POW10_OFFSET[idx] + block_index`.

## Control Flow

There is no executable control flow inside this chunk. Runtime control flow appears in the consumer:

- `FloatToString::get_positive_block` computes a coarse exponent bucket `idx`, then a decimal `block_index`.
- In table mode, it selects one `POW10_SPLIT` row by adding `POW10_OFFSET[idx]` and `block_index`.
- The selected five-limb value is multiplied with the floating mantissa via `internal::mul_shift_mod_1e9`.
- The result is one base-1e9 decimal block used for formatted output.

This chunk therefore affects control flow only indirectly: if any row is wrong, the downstream lookup still succeeds but produces incorrect decimal digits for the exponent/block combinations mapped to this slice.

## State And Invariants

- State is compile-time immutable: the rows are `constexpr` table data with no mutation path.
- Every line in the requested range matches the five-limb initializer shape for `uint64_t[5]`.
- The chunk has no closing brace, declaration boundary, or table transition; it is strictly a middle slice of `POW10_SPLIT`.
- The first four limbs are full 64-bit windows. The fifth limb is also stored as `uint64_t` but, in this table segment, appears as a smaller high word of the 320-bit intermediate representation.
- The values use decimal unsigned literals with a `u` suffix. Larger values rely on normal C++ unsigned literal type selection before conversion to `uint64_t`.
- The local row count and order must remain exactly aligned with `POW10_OFFSET`; inserting, removing, or reordering any row would corrupt all later table-mode positive-block lookups.

## Dependencies

Direct declarations outside this chunk:

- `hdr/stdint_proxy.h` and `<stddef.h>` provide fixed-width integer and size types.
- `TABLE_SHIFT_CONST = 120` controls the shift used with table rows in table mode.
- `IDX_SIZE = 128` controls the exponent bucket size used to select offset ranges.
- `MID_INT_SIZE = 320` fixes the five-limb width of this table.
- `POW10_OFFSET[]` maps positive exponent buckets to starting row offsets in `POW10_SPLIT`.

Generation and maintenance dependency:

- `sources/llvm-project/libc/utils/mathtools/ryu_tablegen.py` contains the generator logic for `POW10_SPLIT` and prints `MID_INT_SIZE // 64` limbs per row. This chunk should be treated as generated numeric data rather than hand-authored logic.

Runtime consumers visible from this chunk's context:

- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header and uses `POW10_SPLIT` for table-mode positive decimal block extraction.
- Alternate build modes can bypass this table through dyadic-float or integer-calculation paths, but default table-mode correctness depends on these constants.

## Risks

- Silent formatting corruption: a single wrong limb compiles cleanly but can produce incorrect long double decimal output for a narrow set of exponent and block indexes.
- Index drift: because this is a middle slice of a larger positional table, any row insertion/deletion changes the meaning of all subsequent rows relative to `POW10_OFFSET`.
- Review difficulty: the data has no local semantic labels, so correctness cannot be inferred from the chunk alone. It must be validated against the generator or independent conversion tests.
- Large-header cost: the table is a huge `constexpr` object in a header. Any change can increase compile-time churn or object data differences in all translation units that include long-double formatting support.
- Literal portability sensitivity: the decimal constants are intended to fit `uint64_t`; malformed suffixes, accidental signed literals, or values above `UINT64_MAX` would become compile-time portability hazards.

## Unresolved Cross-Chunk References

- The declaration of `POW10_SPLIT`, table constants, header guard, and includes are outside this chunk at the top of the file.
- The preceding rows before line 7730 determine the absolute offset alignment for this chunk's first row.
- Rows after line 10254 continue the same `POW10_SPLIT` table through its closing brace near line 35959; this chunk cannot establish total table length.
- `POW10_OFFSET` entries outside this chunk determine which exponent buckets and positive decimal block indexes map into rows 7670-10194.
- `float_to_string.h` defines the consumer logic and its build-mode switches; this chunk alone does not show whether a given build uses table mode or generated-on-demand alternatives.
- The generator script documents the intended mathematical construction, but this chunk does not include generator inputs, checksums, or comments tying individual rows back to exponent/block pairs.


### chunk_25c45d97d6b7_0005 lines 10255-12776

# Chunk Research: chunk_25c45d97d6b7_0005

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 10255-12776

## Scope And Role

This chunk is a middle slice of LLVM libc's generated long-double Ryu constant table. It contains only initializer rows for `constexpr uint64_t POW10_SPLIT[][5]`, declared earlier at line 59. The requested range starts at table row line 10255 and ends at line 12776, so it is not a standalone declaration and has no local opening or closing syntax.

Each visible line is one five-limb unsigned integer initializer of the form `{uint64_t, uint64_t, uint64_t, uint64_t, uint64_t}`. The chunk covers 2,522 consecutive rows, approximately `POW10_SPLIT[10195]` through `POW10_SPLIT[12716]` if counting the first initializer at line 60 as index 0.

The table is used by long-double float-to-decimal conversion in table mode. It stores precomputed split pieces of decimal power data so conversion code can fetch a bounded-width `UInt<MID_INT_SIZE>` value rather than calculating the same value at runtime.

## APIs And Data Defined

- This chunk does not introduce a new C++ symbol; it contributes rows to the already-open `POW10_SPLIT[][5]` array.
- The array element type is `uint64_t[5]`, matching `MID_INT_SIZE = (256 + 64)` from the file header.
- The visible rows are numeric data only. There are no function definitions, macros, comments, type declarations, namespaces, or preprocessor branches in this range.
- Values use unsigned integer suffixes (`u`) and are intended to initialize 64-bit limbs. Many rows have five nonzero limbs, while occasional rows contain trailing zero limbs where the represented value fits in fewer limbs.
- The surrounding header also defines `TABLE_SHIFT_CONST = 120`, `IDX_SIZE = 128`, and `POW10_OFFSET[]`; those constants define how consumers locate entries in this table.

## Control Flow

There is no executable control flow inside the chunk. The implied consuming flow is visible in `sources/llvm-project/libc/src/__support/float_to_string.h`:

1. Long-double formatting computes a coarse positive exponent index as `idx = ceil(exponent / IDX_SIZE)` for nonnegative exponent regions.
2. It computes `pos_exp = idx * IDX_SIZE`.
3. In table mode, it loads `val = POW10_SPLIT[POW10_OFFSET[idx] + block_index]`.
4. It uses `TABLE_SHIFT_CONST + pos_exp - exponent` as the shift amount.
5. It passes the mantissa, loaded table value, and shift amount into `internal::mul_shift_mod_1e9` to produce a 9-digit decimal block.

This chunk can therefore affect any positive-exponent long-double conversion whose `POW10_OFFSET[idx] + block_index` lands between the visible table indices. It does not participate in the negative-exponent path, which uses `POW10_SPLIT_2`.

## State And Data Effects

- The chunk defines immutable compile-time data. It performs no reads, writes, allocation, locking, I/O, or mutation.
- At runtime, the data is read as part of decimal digit extraction for long-double formatting.
- The state modeled by each row is a precomputed multi-precision integer fragment. Consumers treat the five limbs as a `UInt<MID_INT_SIZE>` value and then multiply/shift it against the floating-point mantissa.
- Correctness depends on exact row order. There is no per-row label, so `POW10_OFFSET[]` and `block_index` identify entries only by array position.

## Dependencies

- `hdr/stdint_proxy.h` supplies the fixed-width integer types used by the table declaration.
- `<stddef.h>` supplies `size_t` for the file-level constants.
- `float_to_string.h` includes this header and depends on `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, `POW10_OFFSET[]`, and `POW10_SPLIT`.
- `POW10_OFFSET[]` is the indexing map for the positive table. It must remain synchronized with the number and ordering of rows in `POW10_SPLIT`.
- The alternative calculation paths in `float_to_string.h` (`LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT` and `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`) bypass this precomputed table; this chunk matters when table mode is selected.
- The later `POW10_SPLIT_2[][5]` table, beginning at line 35960, serves the negative-exponent path and is separate from this chunk.

## Risks And Invariants

- The primary invariant is bit-exact generated data. A single wrong limb can produce incorrect decimal digits while leaving the program well-formed and likely compiling cleanly.
- Row order is as important as row content. Inserting, deleting, sorting, or rewrapping rows without updating `POW10_OFFSET[]` would shift every later lookup.
- The chunk starts and ends mid-array. Local syntax validation of only this range is impossible because the declaration begins before line 10255 and closes much later at line 35958.
- The five-limb shape must remain consistent. Adding or removing a limb from any row would break the initializer contract or corrupt the represented `UInt<MID_INT_SIZE>` value.
- The `u` suffixes and unsigned interpretation matter. Treating large literals as signed or narrowing them would be unsafe for values above signed 64-bit range.
- Because the table is generated-style data, manual review cannot easily prove mathematical correctness. Regression tests for long-double formatting and generator/source-of-truth checks are the practical validation mechanisms.
- Trailing zero limbs are expected for some rows and should not be normalized away unless the entire table format and offsets are regenerated consistently.

## Unresolved Cross-Chunk References

- The `POW10_SPLIT` declaration, constants, include guard, and indexing arrays are before this chunk.
- The beginning of this logical table is before line 10255; many earlier rows are required for correct `POW10_OFFSET[]` indexing.
- The continuation and closing brace of `POW10_SPLIT` are after line 12776, with the table closing at line 35958.
- The negative-exponent table `POW10_SPLIT_2` and its offsets are outside this range.
- The exact generator or script that produced these constants is not visible in this chunk.
- End-to-end behavior depends on conversion logic in `float_to_string.h`, especially `get_positive_block`, `mul_shift_mod_1e9`, and long-double format-specific parameters outside this source slice.


### chunk_1d328b074198_0006 lines 12777-15294

# Chunk Research: chunk_1d328b074198_0006

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 12777-15294

## Scope

This chunk is a contiguous middle segment of the generated `constexpr uint64_t POW10_SPLIT[][5]` table. The table starts at line 59 and continues beyond this range until before `POW10_SPLIT_2` begins at line 35960, so this chunk is not a complete declaration by itself.

The requested range contains 2,518 initializer rows. Every visible line has the same row shape:

```c++
{<uint64_t limb0>u, <uint64_t limb1>u, <uint64_t limb2>u, <uint64_t limb3>u, <uint64_t limb4>u},
```

The values are precomputed unsigned 64-bit limbs for long-double Ryu printf conversion in mega-table mode. Many rows have zero high limbs, which appears intentional for table entries whose represented integer fits in fewer than five 64-bit words.

## APIs And Data Defined

- This chunk contributes rows to the public header-level constant `POW10_SPLIT`.
- The row type is a five-element `uint64_t` aggregate. Consumers load a row into `UInt<MID_INT_SIZE>`, where this header sets `MID_INT_SIZE` to `256 + 64`, matching five 64-bit limbs.
- The table is paired with header constants and offsets defined earlier in the same file: `TABLE_SHIFT_CONST = 120`, `IDX_SIZE = 128`, `POW10_OFFSET[]`, and `MID_INT_SIZE`.
- The chunk does not introduce new names, functions, classes, macros, namespaces, or include directives. Its API effect is positional: each row's meaning depends on its exact index in `POW10_SPLIT`.
- Because `POW10_SPLIT` has an inferred first dimension, adding, deleting, or reordering rows changes all later positional table entries without producing a local type error.

## Control Flow

There is no executable control flow in this chunk. The control flow that reaches this data is in `sources/llvm-project/libc/src/__support/float_to_string.h`.

For positive-block table mode, `FloatToString::get_positive_block` computes a coarse exponent bucket and block index, then reads:

```c++
val = POW10_SPLIT[POW10_OFFSET[idx] + block_index];
```

It then computes `shift_amount = TABLE_SHIFT_CONST + pos_exp - exponent` and passes the mantissa, selected 320-bit table value, and shift to `internal::mul_shift_mod_1e9`. The result is one 9-digit decimal block.

This chunk therefore affects conversion flow only through table lookup results. Any incorrect row can cause wrong decimal digits for the long-double exponent/block combinations that map to that row.

## State And Data Effects

- The chunk has no mutable state and performs no reads, writes, allocation, or initialization with side effects.
- Its data is compile-time `constexpr` storage in a header. Including it in mega-table builds can materially affect binary size because the full long-double table is large.
- Runtime state affected indirectly is the decimal output produced by long-double formatting paths. The selected row becomes the multiplicative fixed-point approximation used to compute a base-1e9 digit block.
- The position of this chunk inside `POW10_SPLIT` is part of the state contract. `POW10_OFFSET[idx]` values from the same header must continue to point at the correct rows after all preceding chunks are assembled.

## Dependencies

- `hdr/stdint_proxy.h` supplies fixed-width integer types used by the table declaration.
- `<stddef.h>` supplies `size_t` for the surrounding constants.
- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` is defined.
- `float_to_string.h` depends on `POW10_SPLIT`, `POW10_OFFSET`, `TABLE_SHIFT_CONST`, `IDX_SIZE`, and `MID_INT_SIZE` for table-mode positive exponent/block conversion.
- The table row representation depends on `src/__support/big_int.h` through `UInt<MID_INT_SIZE>`, which must accept assignment or construction from a five-limb aggregate row.
- The mathematical contract comes from the Ryu Printf algorithm described in `float_to_string.h`: rows approximate powers needed to evaluate `floor((mantissa * 2^exponent) / 10^i) % 10^9` using fixed-point table multiplication.

## Risks And Invariants

- Exact row order is critical. There are no per-row labels, so a one-line insertion/deletion silently shifts every later lookup.
- Each row must contain exactly five unsigned 64-bit limbs. A missing limb or extra value would be caught by compilation, but a transposed or wrong numeric limb would compile and produce wrong formatted output.
- Numeric suffixes are part of type safety. The `u` suffix keeps values unsigned; removing it can introduce signed-literal diagnostics or portability problems for values above signed 64-bit range.
- Zero limbs are common and should not be treated as missing data. In this range, 1,135 row lines contain at least one `0u`.
- The rows are generated-looking constants. Manual edits are high risk because correctness is not locally derivable from neighboring rows.
- The table is only used in the mega long double table configuration. Other configurations may use integer calculation or dyadic-float paths, so tests must explicitly exercise the table mode to validate this data.
- Bounds safety is cross-table: `POW10_OFFSET[idx] + block_index` must remain inside `POW10_SPLIT`. This chunk alone cannot prove that invariant.

## Unresolved Cross-Chunk References

- The start of `POW10_SPLIT` at lines 59-12776 is outside this chunk and determines the absolute index of the first row here.
- Rows after line 15294 continue the same `POW10_SPLIT` initializer; the row at line 15295 is the immediate successor and must remain adjacent.
- The closing brace and semicolon for `POW10_SPLIT` are outside this chunk, before line 35960.
- `POW10_OFFSET[]` is defined earlier in the file and maps exponent buckets to row ranges; this chunk cannot identify which specific `idx`/`block_index` pairs correspond to its rows without counting all previous rows against those offsets.
- `float_to_string.h` contains the consuming algorithm and conditional compilation paths; this chunk only exposes the table data, not the call sites or tests.
- The generator or source script for these constants is not visible in this chunk, so the authoritative derivation of each limb value remains external.


### chunk_36dea9493cfd_0007 lines 15295-17813

# Chunk Research: chunk_36dea9493cfd_0007

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 15295-17813

## Scope

This chunk is a middle slice of the generated/derived long-double Ryu conversion constants header. It contains only initializer rows inside `constexpr uint64_t POW10_SPLIT[][5]`, which begins at line 59 and continues until line 35958. The requested range does not include a declaration, closing brace, namespace boundary, function, macro, or comment.

The visible rows are table entries for long-double positive-exponent decimal block extraction in the "mega long double table" configuration. Interpreting the first row of `POW10_SPLIT` as row 0 at source line 60, this chunk covers rows 15235-17753 inclusive, for 2519 five-limb entries. Using the visible `POW10_OFFSET[]` index table from the top of the file, those rows span the tail of coarse exponent bucket 83, all of buckets 84 through 89, and the start of bucket 90:

- bucket 83: rows 14924-15283, visible overlap rows 15235-15283.
- bucket 84: rows 15284-15647, fully visible.
- bucket 85: rows 15648-16015, fully visible.
- bucket 86: rows 16016-16387, fully visible.
- bucket 87: rows 16388-16764, fully visible.
- bucket 88: rows 16765-17145, fully visible.
- bucket 89: rows 17146-17530, fully visible.
- bucket 90: rows 17531-17920, visible overlap rows 17531-17753.

## APIs And Data Defined

- No new API symbol starts in this chunk. The chunk contributes data rows to the already-open `POW10_SPLIT` constant array.
- Each source line in the range is one `uint64_t[5]` aggregate initializer such as `{14021115617894888008u, 12267054731081136266u, 4666035930468747835u, 9207731804665699754u, 664644u}` at line 15295.
- Every visible initializer has exactly five unsigned integer literals, matching `POW10_SPLIT[][5]` and the `MID_INT_SIZE = 256 + 64` representation used by the long-double path.
- The literals are raw precomputed limbs. The header gives no per-row names, comments, or semantic tags inside this range; row meaning comes from position in `POW10_SPLIT` and offsets in `POW10_OFFSET[]`.
- The final row in this range is still comma-terminated at line 17813, confirming the array continues into the next chunk.

## Control Flow

There is no executable control flow in this chunk. Control flow is introduced by consumers, principally `sources/llvm-project/libc/src/__support/float_to_string.h`.

In the table-mode long-double positive path, `FloatToString::get_positive_block` computes a coarse index:

- `idx = ceil(exponent / IDX_SIZE)` for nonnegative exponents, with `IDX_SIZE == 128` in this header.
- `pos_exp = idx * IDX_SIZE`.
- `val = POW10_SPLIT[POW10_OFFSET[idx] + block_index]`.
- `val` is passed to `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)` to return a 9-digit block.

This chunk therefore participates only when that computed table position falls between rows 15235 and 17753. The visible rows are reached indirectly through the caller's floating-point exponent and requested decimal block index.

## State And Data Effects

- The chunk has no mutable state, side effects, allocation, I/O, or synchronization.
- It affects program behavior through compile-time constant data embedded in libc when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` includes `ryu_long_double_constants.h`.
- The data controls decimal digit generation for long-double `printf`/formatting paths. A wrong row value can produce incorrect decimal blocks even though compilation succeeds.
- Table row order is stateful in practice: `POW10_OFFSET[idx] + block_index` is positional, so inserting, deleting, reordering, or changing comma structure in this chunk would misalign later lookups.

## Dependencies

- This chunk depends on the header-level declarations outside the requested range: include guard, `hdr/stdint_proxy.h`, `<stddef.h>`, `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, and the `POW10_OFFSET[]` array.
- `float_to_string.h` includes this file only when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` is defined.
- Runtime consumers depend on `UInt<MID_INT_SIZE>`, `internal::mul_shift_mod_1e9`, exponent/block-index calculations, and the Ryu Printf algorithm implementation in `float_to_string.h`.
- The neighboring `POW10_SPLIT_2` table is not part of this chunk; it services negative-exponent table mode through `POW10_OFFSET_2[]` and `MIN_BLOCK_2[]`.

## Risks And Invariants

- The main invariant is exact numeric fidelity. These constants are algorithmic data, not arbitrary examples; modifying a single limb can create silent conversion errors.
- Every row must remain a five-limb initializer compatible with `uint64_t[5]`. A missing value or extra value would be a compile-time failure; a swapped or mistyped value may only appear as wrong formatted output.
- Positional indexing is fragile. The requested slice begins and ends mid-bucket, so local row counts cannot validate table completeness without adjacent chunks and `POW10_OFFSET[]`.
- Numeric literals use the `u` suffix and rely on conversion to `uint64_t`. Values greater than 32 bits are common; tooling must preserve the full decimal text and not truncate to 32-bit arithmetic.
- The positive table and offset table must agree. In this chunk, visible rows cross bucket boundaries at rows 15284, 15648, 16016, 16388, 16765, 17146, and 17531; any offset drift would make `block_index` select the wrong precomputed power.
- Because this header is huge, formatter or generator changes can produce large binary-size and compile-time effects even when semantics are unchanged.

## Unresolved Cross-Chunk References

- The declaration and opening rows of `POW10_SPLIT` are before this chunk, so this slice is not syntactically meaningful on its own.
- The remainder of bucket 90 and all later `POW10_SPLIT` rows are after this range; bucket 90 is only partially visible here.
- The origin/generator for these constants is not visible in the chunk, so the exact mathematical derivation of each five-limb row must be verified outside this range.
- The formatting entry points and tests that exercise these rows are outside this chunk, mostly through `float_to_string.h` and libc printf/long-double conversion tests.
- The negative-exponent table `POW10_SPLIT_2` begins far later and is not covered here, even though it shares the same limb shape and table-mode constants.


### chunk_27ef53986d5f_0008 lines 17814-20327

# Chunk Research: chunk_27ef53986d5f_0008

Source: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 17814-20327

## Scope

This chunk is a middle segment of the generated `constexpr uint64_t POW10_SPLIT[][5]` initializer. It contains 2,514 consecutive rows, each with five unsigned integer limbs. There are no declarations, functions, preprocessor branches, namespaces, comments, or closing braces inside the requested range; every line is one array element.

The enclosing header defines constants for LLVM libc's Ryu-based floating-point-to-string support when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` selects the long-double table. The relevant surrounding declarations are:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `MID_INT_SIZE = 256 + 64`
- `POW10_OFFSET[]`
- `POW10_OFFSET_2[130]`
- `MIN_BLOCK_2[130]`
- `POW10_SPLIT[][5]`, which begins at line 59 and continues past this chunk to line 35958
- `POW10_SPLIT_2[][5]`, which begins after `POW10_SPLIT` at line 35960

## APIs and Data Contract

The chunk contributes only to the exported header-level constant object `POW10_SPLIT`. Because the array is declared as `constexpr uint64_t POW10_SPLIT[][5]`, each row in this chunk is a compile-time `UInt<MID_INT_SIZE>`-compatible value split into five 64-bit words.

The visible row shape is consistent across the chunk:

- The first four fields commonly span full `uint64_t` values.
- The fifth field is a smaller unsigned limb or metadata-like high word, still stored as `uint64_t`.
- All literals carry the `u` suffix, so the initializer relies on standard unsigned integer conversion into `uint64_t` elements.

No row labels or local indexes are present. Consumers must address these rows through the enclosing table's offset arrays, not through names defined in this chunk.

## Control Flow

There is no local control flow in this range. The control flow is entirely in consumers, especially `sources/llvm-project/libc/src/__support/float_to_string.h`.

The table-backed positive block path does the relevant lookup as:

```cpp
val = POW10_SPLIT[POW10_OFFSET[idx] + block_index];
```

That lookup occurs in `FloatToString<T>::get_positive_block` when table mode is active. The index `idx` is derived from the binary exponent using `IDX_SIZE`, and `block_index` identifies a 9-digit decimal block. After lookup, the selected five-limb value is multiplied against the mantissa through `internal::mul_shift_mod_1e9`, with a shift based on `TABLE_SHIFT_CONST`, the coarse positive exponent, and the actual exponent.

Negative-exponent table mode uses `MIN_BLOCK_2`, `POW10_OFFSET_2`, and `POW10_SPLIT_2`, not rows from this chunk.

## State

This chunk has no mutable state. Its data is compile-time immutable and shared through the header. State affected by these rows lives in consuming conversion objects:

- `FloatToString<T>` stores `exponent` and `mantissa`.
- Positive block requests compute an index into `POW10_SPLIT`.
- The returned row becomes a temporary `UInt<MID_INT_SIZE> val`.
- `val` is consumed immediately to compute one decimal digit block.

The correctness state invariant is table alignment: rows in this chunk must remain in exact generated order relative to all rows before and after it, because `POW10_OFFSET` encodes positions into the single contiguous `POW10_SPLIT` array.

## Dependencies

Direct dependencies visible from the enclosing file:

- `hdr/stdint_proxy.h` provides fixed-width integer types such as `uint32_t`, `uint16_t`, and `uint64_t`.
- `<stddef.h>` provides `size_t`.
- The constants are intended to be included by `float_to_string.h` under `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE`.

Consumer-side dependencies visible from `float_to_string.h`:

- `UInt<MID_INT_SIZE>` must be constructible from a five-limb initializer row.
- `internal::mul_shift_mod_1e9` consumes the selected row as a multiprecision value.
- `POW10_OFFSET` and `IDX_SIZE` determine which contiguous subsection of `POW10_SPLIT` is valid for a given exponent.
- `TABLE_SHIFT_CONST` must match the precomputed table generation parameters.

## Risks

- Off-by-one or accidental row deletion in this chunk would silently corrupt all later `POW10_SPLIT` indexing because the array has no per-row identifiers.
- Manual edits are high risk: the table appears generated, and a single wrong limb would produce incorrect decimal conversion for specific long-double exponent/block combinations.
- The unsized first dimension of `POW10_SPLIT` means the compiler accepts the available row count; semantic validity depends on `POW10_OFFSET` values staying synchronized with the generated rows.
- Because this chunk is only a middle segment, it cannot be validated independently for complete table size, final braces, or offset coverage.
- Large constexpr table size affects compile time and binary size when the mega long-double table macro is enabled.

## Unresolved Cross-Chunk References

- The declaration of `POW10_SPLIT` and the first rows are outside this chunk at lines 59 and following.
- The end of `POW10_SPLIT` is outside this chunk at line 35958, so this chunk cannot confirm the full row count or closing syntax by itself.
- `POW10_OFFSET[]` values before line 59 map exponents to row ranges that may enter this chunk, but the chunk does not reveal which decimal exponent groups correspond to its rows.
- Rows immediately before line 17814 and after line 20327 are required to preserve contiguous indexing.
- `POW10_SPLIT_2` and negative-block handling are separate cross-chunk data and are not defined here.


### chunk_2cba0a9da9d4_0009 lines 20328-22840

# Chunk Research: chunk_2cba0a9da9d4_0009

Source: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`  
Line range: 20328-22840

## Scope

This chunk is a middle slice of the `constexpr uint64_t POW10_SPLIT[][5]` initializer in `ryu_long_double_constants.h`. The enclosing header provides precomputed Ryu conversion constants for LLVM libc long-double formatting. The chunk contains 2,513 consecutive table rows, each written as a five-limb unsigned initializer:

```c++
{limb0, limb1, limb2, limb3, limb4},
```

There are no function definitions, branches, macros, type declarations, comments, or named APIs inside the requested line range itself. Its behavior is entirely data-driven through consumers of the enclosing `POW10_SPLIT` table.

## APIs And Data Shape

- Visible exported object fragment: `POW10_SPLIT[][5]`, declared earlier in the same file as a `constexpr uint64_t` two-dimensional array.
- Each row maps to a `UInt<MID_INT_SIZE>` value when consumed by table-mode float-to-string code. In this long-double constants header, `MID_INT_SIZE` is `(256 + 64)`, so five 64-bit limbs match the 320-bit storage width.
- Values use unsigned integer suffixes (`u`). Although many entries exceed 32 bits, C++ literal typing promotes them to a wide enough unsigned type before initialization into `uint64_t`.
- The requested lines are not aligned with the full array declaration or terminator. The chunk starts immediately after another valid row and ends immediately before another valid row, so it is only meaningful as part of the surrounding initializer.

## Control Flow

This chunk has no local control flow. Runtime control flow is external:

- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header for long-double table mode.
- In positive exponent/block handling, `get_positive_block` computes an index `idx`, then loads `val = POW10_SPLIT[POW10_OFFSET[idx] + block_index]`.
- The loaded five-limb value is later passed to `internal::mul_shift_mod_1e9` with the mantissa and a shift derived from `TABLE_SHIFT_CONST`, `idx * IDX_SIZE`, and the binary exponent.

For this specific slice, the visible `POW10_OFFSET` boundaries show it covers parts of multiple positive-table coarse sections. The range begins inside the section around offsets `19933..20348`, includes all rows for offsets `20348..22489`, and ends inside the section `22489..22930`. Cross-chunk consumers depend on adjacent chunks for the beginning and end of those sections.

## State And Invariants

- The data is compile-time immutable (`constexpr`) and has no mutable state.
- Row order is semantically significant. Offsets in `POW10_OFFSET` address rows by absolute position in the full `POW10_SPLIT` table; sorting, deduplicating, inserting, or deleting rows would corrupt conversions.
- Each row must retain exactly five limbs to preserve aggregate initialization compatibility with `UInt<320>`/`uint64_t[5]` usage.
- Several rows contain zero high limbs, for example transitions where later limbs become `0u`. These are likely intentional representations of smaller big integers within the fixed five-limb width, not padding that can be removed.
- The fifth limb is frequently much smaller than full 64-bit range, but it remains part of the same fixed-width representation.

## Dependencies

Direct dependencies visible from the enclosing file:

- `hdr/stdint_proxy.h` supplies fixed-width integer aliases such as `uint32_t`, `uint64_t`, and `uint16_t`.
- `<stddef.h>` supplies `size_t`.
- Constants declared before this table include `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, `POW10_OFFSET`, `POW10_OFFSET_2`, and `MIN_BLOCK_2`.

External consumer dependencies visible from repository search:

- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header.
- `float_to_string.h` table mode uses `POW10_SPLIT` for positive blocks and `POW10_SPLIT_2` plus `POW10_OFFSET_2`/`MIN_BLOCK_2` for negative blocks.
- Compile-time configuration macros can select dyadic-float or integer-calculation modes instead of table mode, but the constants remain the table-mode data source.

## Risks

- Data corruption risk is high: any single changed literal may produce subtly incorrect decimal digits for a narrow long-double exponent/block combination.
- Boundary risk is high because the chunk starts and ends mid-array and mid-offset-region. Validation must merge with adjacent chunks before reasoning about complete `POW10_OFFSET` sections.
- Reviewability risk is high because this is generated numeric data with little local semantic signal; correctness should be checked against the generator or upstream LLVM source, not by manual inspection.
- ABI/API risk is low inside this chunk because it adds no names and changes no type signatures.
- Build risk exists if any row loses a comma, brace, suffix, or limb, because the surrounding aggregate initializer depends on strict syntax continuity.

## Unresolved Cross-Chunk References

- The opening declaration of `POW10_SPLIT`, header constants, include guard, and earlier rows are outside this chunk.
- The closing rows of `POW10_SPLIT` and transition to `POW10_SPLIT_2` occur after this chunk.
- Full validation requires checking `POW10_OFFSET` values against complete row counts across all chunks. This slice alone cannot prove that every offset maps to a valid row.
- The generation method for these constants is not visible in this chunk. A merged report should identify the upstream/generated source of the Ryu long-double tables if available.
- Consumer behavior in `float_to_string.h` is only referenced by repository search and nearby context, not defined in this source chunk.


### chunk_0d486066d700_0010 lines 22841-25356

# Chunk Research: chunk_0d486066d700_0010

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 22841-25356

## Scope

This chunk is a data-only slice of the `constexpr uint64_t POW10_SPLIT[][5]` initializer declared near the top of `ryu_long_double_constants.h`. The chunk starts and ends in the middle of that table: line 22841 is a table row, and line 25356 is also a table row followed immediately by more rows in the next chunk.

The chunk contains 2,516 consecutive initializer rows. Each row has five unsigned integer limbs:

```c++
{uint64_limb_0, uint64_limb_1, uint64_limb_2, uint64_limb_3, uint64_limb_4}
```

Most values are full-width decimal `uint64_t` constants with a `u` suffix. Some rows are sparse and use zero limbs, for example rows 22988-22990, 23433-23435, 23883-23885, 24337-24339, 24795-24797, and 25257-25259. Those sparse rows appear to mark transitions within the generated table data, but the exact group boundaries require the offset arrays and neighboring rows outside this chunk.

## APIs And Data Surface

This chunk contributes entries to the header-level API/data symbol:

- `constexpr uint64_t POW10_SPLIT[][5]`

The surrounding header also defines the indexing and arithmetic constants used with this table:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `MID_INT_SIZE = 256 + 64`
- `POW10_OFFSET[]`
- `POW10_OFFSET_2[130]`
- `MIN_BLOCK_2[130]`
- `POW10_SPLIT_2[][5]`

This chunk does not introduce functions, types, macros, namespaces, or control statements. Its observable API effect is compile-time availability of these specific rows as part of `POW10_SPLIT`.

## Control Flow

There is no local control flow in lines 22841-25356. Control flow is external and table-driven.

The visible consumer path is in `sources/llvm-project/libc/src/__support/float_to_string.h`. In table mode, positive-block conversion computes:

```c++
idx = ceil(exponent / IDX_SIZE) for non-negative exponents, otherwise 0;
pos_exp = idx * IDX_SIZE;
val = POW10_SPLIT[POW10_OFFSET[idx] + block_index];
shift_amount = TABLE_SHIFT_CONST + pos_exp - exponent;
digits = mul_shift_mod_1e9(mantissa, val, shift_amount);
```

This means rows in this chunk are selected indirectly by `POW10_OFFSET[idx] + block_index`, not by symbolic names. The same `float_to_string.h` code uses `POW10_SPLIT_2`, `POW10_OFFSET_2`, and `MIN_BLOCK_2` for negative exponent paths, but this chunk belongs to the positive split table.

## State

The state is immutable compile-time data. There are no mutable globals or runtime side effects in this chunk.

Each row represents a five-limb `UInt<MID_INT_SIZE>`-compatible value. With `MID_INT_SIZE` set to 320 bits, the five `uint64_t` limbs match the storage width expected by the long-double table-mode conversion path.

The chunk's correctness depends on preserving:

- row order;
- exact decimal limb values;
- row count and continuity with previous and next chunks;
- the five-limb shape for every initializer;
- sparse zero-limb rows where present.

## Dependencies

Direct declarations required by this chunk are outside the chunk:

- `uint64_t` comes from `hdr/stdint_proxy.h`.
- `size_t` comes from `<stddef.h>`.
- The enclosing declaration `constexpr uint64_t POW10_SPLIT[][5] = {` begins at line 59.
- The table closes much later, before `POW10_SPLIT_2` begins at line 35960.

Runtime/compile-time consumers visible outside this file include:

- `float_to_string.h`, which uses `POW10_SPLIT`, `POW10_OFFSET`, `IDX_SIZE`, `TABLE_SHIFT_CONST`, and `MID_INT_SIZE`.
- `internal::mul_shift_mod_1e9`, which receives the selected five-limb value.
- `UInt<MID_INT_SIZE>`, which stores the selected row for arithmetic.

## Risks

The main risk is silent numeric corruption. Because the rows are generated constants with no local semantic labels, changing a single digit, moving a row, inserting a row, or deleting a row can produce wrong decimal conversion results while still compiling.

Indexing risk is high because consumers address rows through `POW10_OFFSET[idx] + block_index`. Any mismatch between this chunk's physical row positions and `POW10_OFFSET[]` will select the wrong precomputed power data.

Boundary risk is present because this chunk starts and ends mid-initializer table. A merge, formatting operation, or chunk-local edit can accidentally duplicate or omit the boundary rows around lines 22840/22841 and 25356/25357.

Type risk is low if values remain as integer literals accepted for `uint64_t`, but the suffix style is inconsistent with strict fixed-width spelling: literals use `u`, not `ULL`. The existing file relies on the compiler selecting an unsigned integer type wide enough for large decimal constants. Any tooling that rewrites suffixes or parses these values with narrower assumptions could break the table.

Sparse rows with several zero limbs are especially risky. They look visually simple but are part of the generated numeric sequence and must not be treated as padding or removable placeholders.

## Unresolved Cross-Chunk References

The exact semantic meaning of each row in this chunk is unresolved without the generator or the complete mapping from `POW10_OFFSET[]` entries to table row ranges.

The previous chunk owns the immediate predecessor row at line 22840 and earlier entries in the same `POW10_SPLIT` table. Continuity with that chunk is required to verify that line 22841 is the next intended row.

The next chunk owns line 25357 and following rows. Continuity with that chunk is required to verify that line 25356 is not the end of a logical group.

The closing size of `POW10_SPLIT` is implicit because the declaration uses `[][5]`. The total row count and the validity of all `POW10_OFFSET[]` lookups can only be verified at full-file or merged-report scope.

The relationship between this positive table and the later `POW10_SPLIT_2` negative table is visible only through shared constants and consumers in `float_to_string.h`; this chunk does not expose how the two generated datasets were derived or validated.


### chunk_727479423856_0011 lines 25357-27865

# Chunk Research: chunk_727479423856_0011

Source: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 25357-27865

## Scope

This chunk is a contiguous run of initializer rows inside the `constexpr uint64_t POW10_SPLIT[][5]` table declared near the top of `ryu_long_double_constants.h`. The slice contains 2,509 rows, each with five unsigned integer limbs. It does not introduce functions, types, preprocessor branches, or declarations; all visible content is table data.

Relative to the start of `POW10_SPLIT` data, this line range corresponds to table entries `POW10_SPLIT[25297]` through `POW10_SPLIT[27805]`.

## APIs And Data Surface

The API surface exposed by this chunk is indirect: these rows are part of the header-level `constexpr` table `POW10_SPLIT[][5]`. Consumers see the table as an array of five-`uint64_t` records used for long-double decimal conversion in table mode.

The surrounding constants that define how this data is indexed are declared outside this chunk:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `MID_INT_SIZE = 256 + 64`
- `POW10_OFFSET[]`, whose entries map a coarse positive binary exponent bucket to an offset into `POW10_SPLIT`

This chunk overlaps these `POW10_OFFSET` buckets:

- bucket `idx=110`, `pos_exp=14080`, entries `25297..25665` within bucket offset range `25199..25665`
- bucket `idx=111`, `pos_exp=14208`, full range `25666..26136`
- bucket `idx=112`, `pos_exp=14336`, full range `26137..26611`
- bucket `idx=113`, `pos_exp=14464`, full range `26612..27091`
- bucket `idx=114`, `pos_exp=14592`, full range `27092..27575`
- bucket `idx=115`, `pos_exp=14720`, entries `27576..27805` within bucket offset range `27576..28063`

## Control Flow

There is no local control flow in this chunk. Runtime control reaches these constants through the table-mode branch in `float_to_string.h`, where positive-exponent block extraction computes:

```cpp
idx = exponent < 0 ? 0 : (exponent + (IDX_SIZE - 1)) / IDX_SIZE;
val = POW10_SPLIT[POW10_OFFSET[idx] + block_index];
shift_amount = TABLE_SHIFT_CONST + pos_exp - exponent;
digits = internal::mul_shift_mod_1e9(mantissa, val, shift_amount);
```

For this chunk to be selected, the computed `POW10_OFFSET[idx] + block_index` must fall in `25297..27805`. The chunk therefore supports positive-power table lookups for high `idx` values around `110..115`, including full and partial coverage as listed above.

## State And Invariants

The data is immutable compile-time state. Each row must preserve the exact five-limb shape expected by `UInt<MID_INT_SIZE>` assignment and by `mul_shift_mod_1e9`.

Observed invariants in the requested line range:

- Every line is a single initializer row of the form `{uint64 limb0, limb1, limb2, limb3, limb4}` with `u` suffixes.
- No row in this chunk closes the table; the enclosing `POW10_SPLIT` declaration continues after line 27865.
- The fifth limb is often much smaller than `uint64_t`, but it is still stored in a `uint64_t` slot and contributes to the multi-limb value.
- The chunk begins and ends in the middle of logical `POW10_OFFSET` buckets, so neighboring chunks are required to reconstruct complete bucket ranges for `idx=110` and `idx=115`.

## Dependencies

Direct dependencies visible from the surrounding declaration are:

- `hdr/stdint_proxy.h` for fixed-width integer types such as `uint64_t`, `uint32_t`, and `uint16_t`
- `<stddef.h>` for `size_t`
- C++ `constexpr` initialization rules for header-defined compile-time arrays

Runtime consumers outside this file depend on:

- `float_to_string.h` table-mode conversion logic
- `UInt<MID_INT_SIZE>` construction/assignment from five-limb table rows
- `internal::mul_shift_mod_1e9` for extracting 9-digit blocks after multiplying by the selected cached power
- `POW10_OFFSET[]` to locate the correct subsection within `POW10_SPLIT`

This chunk is unrelated to `POW10_SPLIT_2`, `POW10_OFFSET_2`, and `MIN_BLOCK_2` except by living in the same constants header. Those are used for negative-exponent paths and begin outside this range.

## Risks

The primary risk is data corruption rather than algorithmic behavior. A single changed limb can silently produce incorrect decimal digits for a narrow long-double exponent/block range.

Specific risks:

- Off-by-one mistakes in `POW10_OFFSET[]` or chunk boundaries would make consumers read the wrong row while still compiling cleanly.
- Reordering, deleting, or inserting any row in this table would invalidate all later offsets.
- Truncating a limb suffix or changing a literal type could affect portability or compile-time interpretation on targets where integer literal typing matters.
- Because this header stores a large generated table, manual review is poor at validating numeric correctness; validation needs conversion tests that hit exponents mapping to table indexes `25297..27805`.
- The chunk ends before bucket `idx=115` completes, so any per-bucket validation must include rows from the following chunk.

## Unresolved Cross-Chunk References

The table declaration starts before this chunk and continues after it. The opening `constexpr uint64_t POW10_SPLIT[][5] = {` is outside the range, as are the final rows and closing brace.

The first visible row is not the first row for bucket `idx=110`; entries `25199..25296` are in the previous chunk. The final visible row is not the last row for bucket `idx=115`; entries `27806..28063` are in the following chunk.

The generation method and source-of-truth for these constants are not visible in this chunk. Numeric correctness must be inferred from the larger generated table or from tests against `float_to_string` behavior.


### chunk_9ffcbb5ab2b3_0012 lines 27866-30375

# Chunk Research: chunk_9ffcbb5ab2b3_0012

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 27866-30375

## Scope

This chunk is a contiguous middle slice of the generated long-double Ryu "mega table" constants. It lies inside the already-open declaration:

`constexpr uint64_t POW10_SPLIT[][5] = { ... };`

The chunk contains 2,510 initializer rows, each with exactly five unsigned integer literals. It has no declarations of its own, no functions, no macros, no namespace blocks, and no local comments. The first visible row is line 27866, and the last visible row is line 30375; both neighboring rows outside the range are also `POW10_SPLIT` entries, so this chunk is not syntactically standalone.

Relative to the start of the `POW10_SPLIT` initializer body, this range covers table rows 27806 through 30315 inclusive. Based on the visible `POW10_OFFSET` array, the range spans the tail of coarse positive-exponent section 113, all of sections 114 through 117, and the beginning of section 118.

## APIs And Data Defined

- The API surface affected by this chunk is the global `constexpr uint64_t POW10_SPLIT[][5]` table declared near the top of `ryu_long_double_constants.h`.
- The row shape is fixed at five `uint64_t` limbs. Consumers assign a selected row directly into `UInt<MID_INT_SIZE>`, where this header sets `MID_INT_SIZE` to `256 + 64`.
- The chunk does not name individual entries. Rows are addressed only by numeric offsets computed elsewhere.
- The companion constants visible earlier in the file are part of the same contract: `TABLE_SHIFT_CONST = 120`, `IDX_SIZE = 128`, `MID_INT_SIZE = 320`, and `POW10_OFFSET[]`.
- The entries in this chunk are positive-exponent table data. Negative-exponent data is stored later in `POW10_SPLIT_2[][5]`, which starts at line 35960 and is outside this chunk.

The key index boundaries intersecting this chunk are:

- `POW10_OFFSET[113] = 27576`; this chunk begins 230 rows into section 113.
- `POW10_OFFSET[114] = 28064`.
- `POW10_OFFSET[115] = 28556`.
- `POW10_OFFSET[116] = 29053`.
- `POW10_OFFSET[117] = 29554`.
- `POW10_OFFSET[118] = 30059`.
- `POW10_OFFSET[119] = 30568`; this chunk ends 256 rows before that next section boundary.

## Control Flow

There is no executable control flow inside this chunk. Runtime behavior is data-driven through table lookup in `sources/llvm-project/libc/src/__support/float_to_string.h`.

When `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` is enabled, `float_to_string.h` includes this header. In table mode, positive-block generation follows this path:

1. `FloatToString<T>::get_positive_block(int block_index)` computes `idx` as `ceil(exponent / IDX_SIZE)` for nonnegative exponents, or `0` for certain negative-but-in-range exponents.
2. It computes `pos_exp = idx * IDX_SIZE`.
3. It reads `POW10_SPLIT[POW10_OFFSET[idx] + block_index]`.
4. It uses `TABLE_SHIFT_CONST + pos_exp - exponent` as the shift amount.
5. It passes the mantissa, selected five-limb table value, and shift amount to `internal::mul_shift_mod_1e9`.

This chunk therefore participates whenever the computed positive table index falls in rows 27806-30315. With the offset boundaries above, this means positive exponent coarse indexes 113 through 118 for relevant `block_index` subranges.

## State And Data Effects

- The chunk defines immutable compile-time data only.
- It performs no reads, writes, allocation, synchronization, or initialization logic beyond C++ constant initialization.
- Consumer-visible state is the produced decimal digit block in long-double formatting. A changed row can alter `printf`/conversion output for long double values whose exponent and block index select that row.
- The five limbs are positional. Reordering a row, dropping a row, changing one literal, or changing the row count before this chunk shifts every later index and corrupts lookups even if the file still compiles.
- All literals in the requested range match the expected row pattern of five unsigned integer constants followed by a comma.

## Dependencies

- `hdr/stdint_proxy.h` supplies fixed-width integer types used by the constants.
- `<stddef.h>` supplies `size_t` for the nearby size constants.
- `float_to_string.h` is the main visible consumer. It includes this header only under `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE`.
- `FloatToString<T>::get_positive_block` depends on `POW10_OFFSET`, `IDX_SIZE`, `TABLE_SHIFT_CONST`, `MID_INT_SIZE`, and `POW10_SPLIT` agreeing with each other.
- `internal::mul_shift_mod_1e9`, `UInt<MID_INT_SIZE>`, mantissa extraction, and exponent normalization in `float_to_string.h` determine how these limbs become base-1e9 decimal output blocks.
- The generated constants are part of LLVM libc's Ryu Printf implementation for long double conversion; correctness depends on the generator or upstream source data, which is not present in this chunk.

## Risks And Invariants

- The primary invariant is exact table fidelity. The numbers are opaque generated constants; local inspection cannot reconstruct or validate their mathematical origin.
- `POW10_OFFSET` must continue to point to the correct row boundaries in `POW10_SPLIT`. Inserting or deleting a row in this chunk would silently misalign every later lookup.
- Each row must retain exactly five `uint64_t`-compatible unsigned literals. Consumers expect assignment into a 320-bit integer representation.
- The chunk starts and ends mid-table. Standalone parsers, formatters, or validators must include surrounding chunks to see the declaration, opening brace, closing brace, and semicolon.
- The chunk crosses multiple coarse `idx` regions. A bad value near a `POW10_OFFSET` boundary can affect a different exponent bucket than surrounding rows.
- Because this table is enabled by a compile-time flag and is described as a multi-megabyte performance table, normal builds may not exercise it unless tests explicitly enable `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE`.
- The constants live in the global namespace because this header is included before `float_to_string.h` opens `LIBC_NAMESPACE_DECL`. Moving them into a namespace would require consumer changes.

## Unresolved Cross-Chunk References

- The declaration of `POW10_SPLIT`, the preceding constants, and rows 0-27805 are outside this requested range.
- Rows 30316 through the end of `POW10_SPLIT` are outside this requested range, including the closure of the positive table before line 35960.
- The full `POW10_OFFSET` table is needed to prove every `idx` section has the intended length; this chunk only reveals the data rows.
- The later `POW10_SPLIT_2`, `POW10_OFFSET_2`, and `MIN_BLOCK_2` negative-exponent table contracts are outside this chunk.
- The generator or upstream derivation for these numeric constants is not visible, so mathematical correctness of individual five-limb rows remains unresolved here.
- Long-double formatting call sites and tests that enable the mega-table path are outside this chunk; this report only identifies the table contract and consumer lookup path.


### chunk_bd5a95610fd1_0013 lines 30376-32885

# Chunk Research: chunk_bd5a95610fd1_0013

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 30376-32885

## Scope

This chunk is a contiguous middle section of the generated `constexpr uint64_t POW10_SPLIT[][5]` table declared near line 59. The requested range contains 2,510 initializer rows, corresponding to `POW10_SPLIT` row indices 30316 through 32825 if line 60 is row index 0.

The chunk starts with:

```cpp
{2622213222546860490u, 9807461640160352925u, 14940397843543415397u, 9503410052548034891u, 1021472u},
```

and ends with:

```cpp
{13507375278176215728u, 2850418079477977913u, 6889988543919083399u, 12234065503489028477u, 1333042u},
```

The next row at line 32886 continues the same initializer, so this chunk does not close any declaration.

## APIs And Data Shape

No functions, classes, macros, or new symbols are declared in this slice. Its API surface is its contribution to the existing `POW10_SPLIT` object:

```cpp
constexpr uint64_t POW10_SPLIT[][5]
```

Each row has exactly five unsigned integer literals. The consumer treats each row as a fixed-width multi-limb integer table entry for long-double decimal conversion. The surrounding file also defines related indexing constants and tables:

```cpp
constexpr size_t TABLE_SHIFT_CONST = 120;
constexpr size_t IDX_SIZE = 128;
constexpr size_t MID_INT_SIZE = (256 + 64);
constexpr uint32_t POW10_OFFSET[];
```

Those declarations are outside this chunk but are required to interpret these rows.

## Control Flow

There is no local control flow in this chunk. The relevant control flow is external, in `sources/llvm-project/libc/src/__support/float_to_string.h`, where table mode for positive powers uses:

```cpp
val = POW10_SPLIT[POW10_OFFSET[idx] + block_index];
```

The selected row is then passed to `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)`. Therefore every row in this chunk can affect a particular positive-exponent/block-index decimal digit window when table mode is active.

The lookup path is guarded by compile-time configuration. If `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT` or `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC` is selected, the consumer computes equivalent values instead of reading `POW10_SPLIT`. In default table mode, these rows are directly used.

## State

The only state in this range is immutable compile-time data. There are no mutable globals, static locals, side effects, or initialization-order concerns.

The data is position-sensitive. Its semantic meaning comes from row order, `POW10_OFFSET`, and `block_index`; individual rows have no labels. This chunk includes several sparse/tail entries with zero high limbs and marker-like rows of the form `{1u, 0u, 0u, 0u, ...u}` at lines 30628, 31142, 31660, 32182, and 32709. These appear to be section boundaries within the generated table and must remain in sequence with adjacent rows.

## Dependencies

Direct dependencies visible from the file:

- `hdr/stdint_proxy.h` for fixed-width integer types such as `uint64_t` and `uint32_t`.
- `<stddef.h>` for `size_t`.
- The surrounding `POW10_OFFSET` table for locating a coarse exponent section within `POW10_SPLIT`.
- `TABLE_SHIFT_CONST`, `IDX_SIZE`, and `MID_INT_SIZE`, which must stay compatible with the generated values.

Runtime/consumer dependencies visible outside this chunk:

- `float_to_string.h` includes `ryu_long_double_constants.h`.
- `FloatToString` table mode indexes `POW10_SPLIT` for positive blocks.
- `UInt<MID_INT_SIZE>` must be able to receive the five-limb initializer row.
- `internal::mul_shift_mod_1e9` depends on the row representing the correct shifted power data.

## Risks

- Any row insertion, deletion, or reordering in this chunk would desynchronize `POW10_OFFSET` from `POW10_SPLIT`, causing incorrect decimal digits for affected long-double conversions.
- A single changed literal can produce subtle conversion errors only for the exponent/block combinations that map to that row.
- Because the array bound is inferred, compile-time shape checking only verifies five values per row, not total row count or offset consistency.
- The table is generated-looking and very large, so manual edits are high risk unless backed by the generator or independent verification tests.
- The high-limb zero rows near internal section tails are easy to mistake for padding, but they are part of the indexed data stream.

## Unresolved Cross-Chunk References

- The start of the `POW10_SPLIT` declaration and the first 30,316 rows are in earlier chunks.
- The row immediately before this chunk, line 30375, is needed to verify continuity at the lower boundary.
- The row immediately after this chunk, line 32886, is needed to verify continuity at the upper boundary.
- The close of `POW10_SPLIT` appears later, before `POW10_SPLIT_2` begins at line 35960.
- The generation source for these constants is not visible in this chunk, so the mathematical derivation of each literal remains external.
- The exact exponent ranges covered by row indices 30316-32825 require resolving `POW10_OFFSET` values against `block_index` ranges from adjacent table chunks.


### chunk_ae8059a5733c_0014 lines 32886-35390

# Chunk Research: chunk_ae8059a5733c_0014

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`  
Line range: 32886-35390

## Scope

This chunk is a middle slice of the oversized constant table `POW10_SPLIT[][5]`, declared earlier in the same header as `constexpr uint64_t POW10_SPLIT[][5]`. The lines in this range are exclusively array initializer rows. Each row contains five unsigned integer literals, forming one precomputed 5-limb record for the long-double Ryu conversion tables.

The range begins inside an existing initializer list and ends before the table terminator. It does not include the declaration of `POW10_SPLIT`, the closing `};`, or the subsequent `POW10_SPLIT_2` declaration.

## APIs And Exports

- No new API, type, function, macro, namespace, include, or guard is introduced in this chunk.
- The chunk contributes data to the existing header-level `constexpr uint64_t POW10_SPLIT[][5]` object.
- Because the table is `constexpr` and defined in a header, consumers can index this data at compile time or runtime depending on use-site context.
- The element shape visible here is stable: every initializer has exactly five `uint64_t`-compatible unsigned literals.

## Control Flow

There is no executable control flow in this chunk. The only behavior is compile-time/static initialization of consecutive table entries.

The effective data flow is positional:

- Earlier code declares the table and establishes the row width.
- This chunk supplies a contiguous sequence of rows.
- Later code closes the table and starts `POW10_SPLIT_2`.
- Conversion code elsewhere must use offsets or indices to select rows from `POW10_SPLIT`; this chunk has no local checks that the selected index matches the intended power-of-ten block.

## State And Data

- All state is immutable constant data.
- Each row is a 5-limb numeric record using `u` suffixed integer literals. Large literals depend on `uint64_t` storage from `hdr/stdint_proxy.h`.
- The final limb is often a comparatively small value, while the first four limbs are frequently full-width 64-bit constants. Several rows contain zero in one or more high limbs near table boundaries, but this chunk is mostly dense nonzero table data.
- The chunk's first visible row is:
  `{17685683833935584204u, 3323759861898459029u, 10963349169667025823u, 9031789551588563431u, 3600853u}`
- The chunk's last visible row is:
  `{8007363231101877317u, 6733800516763937102u, 4274779502155879871u, 11467218126562790779u, 1151616u}`

## Dependencies

- Depends on the file-level include `hdr/stdint_proxy.h` for `uint64_t` and `uint32_t`/`uint16_t` used by neighboring tables.
- Depends on `<stddef.h>` for `size_t` used by file-level constants.
- Depends on the earlier `POW10_SPLIT[][5]` declaration for type, row width, linkage semantics, and initializer context.
- Depends on earlier/later chunks preserving exact row order and count, because adjacent offset tables such as `POW10_OFFSET` likely map exponent ranges to positions in this table.
- Runtime consumers are outside this chunk and likely live in the long-double Ryu conversion implementation.

## Risks

- Table correctness is opaque in this chunk. A single mistyped digit, swapped row, missing row, or extra row would compile but could produce incorrect long-double decimal conversion for a narrow exponent range.
- Positional coupling is high. The chunk carries no labels per row, so validation must compare against the generator, upstream LLVM source, or table-count/index invariants.
- The array is very large and header-defined. Compile time, object size, and binary size are affected by how consumers include or instantiate this data.
- The `u` suffix is only `unsigned int` syntactically, but literals too large for that type are assigned an adequate unsigned integer type by C++ literal rules before conversion to `uint64_t`. Portability still depends on standard 64-bit unsigned integer support.
- Manual edits are especially risky because values are precomputed constants with no local derivation or checksum.

## Unresolved Cross-Chunk References

- The exact purpose of each 5-limb record is defined by the declaration and comments, if any, outside this chunk; none are present locally.
- The mapping from powers or exponent blocks to row indices is controlled by `POW10_OFFSET`, `POW10_OFFSET_2`, `MIN_BLOCK_2`, and consumer code outside this range.
- The start index of the first row in this chunk cannot be determined from the chunk alone without counting preceding rows in `POW10_SPLIT`.
- The table closure and transition to `POW10_SPLIT_2` occur after this chunk, so later chunks must confirm row count, syntax closure, and whether this range is near any generated-table boundary.
- Consumer-side bounds checks, if any, are not visible here.


### chunk_59f340ae95ab_0015 lines 35391-38097

# Chunk Research: chunk_59f340ae95ab_0015

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`  
Line range: 35391-38097

## Scope

This chunk is a table-only slice of LLVM libc's long-double Ryu conversion constants. It contains:

- Lines 35391-35957: the tail of `constexpr uint64_t POW10_SPLIT[][5]`, covering table rows 35331-35897 by zero-based position.
- Line 35958: the closing `};` for `POW10_SPLIT`.
- Lines 35960-38097: the declaration and first 2,137 rows of `constexpr uint64_t POW10_SPLIT_2[][5]`, covering rows 0-2136 by zero-based position.

There are no functions, classes, branches, loops, macros, namespaces, or runtime side effects in this range. The observable behavior is entirely through consumers that include this header and index these `constexpr` arrays.

## APIs And Data Provided

The chunk contributes to two header-level constant arrays:

- `POW10_SPLIT[][5]`: a primary table of 320-bit split power-of-10 multipliers, represented as five `uint64_t` limbs per row. The table is declared earlier at line 59 and closed in this chunk at line 35958. The total row count observed for this table is 35,898.
- `POW10_SPLIT_2[][5]`: a secondary table of 320-bit split multipliers for negative-exponent/fractional decimal blocks. This chunk opens the table at line 35960 and provides rows 0-2136 of an 84,515-row initializer that continues far beyond this chunk.

The arrays are part of the include-time constant API of the header. `float_to_string.h` includes this file and, when table mode is enabled, reads these arrays directly. Since the arrays have deduced first dimensions, the initializer row count is part of the implicit contract: offset tables elsewhere in the same file must remain consistent with the actual number and ordering of rows.

## Control Flow

This chunk has no local control flow. Consumer control flow in `sources/llvm-project/libc/src/__support/float_to_string.h` determines whether these rows are used:

- For positive blocks, `get_positive_block` computes `idx` from the binary exponent using `IDX_SIZE == 128`, then reads `POW10_SPLIT[POW10_OFFSET[idx] + block_index]`.
- For negative blocks, `get_negative_block` computes `idx = -exponent / IDX_SIZE`, skips blocks below `MIN_BLOCK_2[idx]`, computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`, bounds-checks against `POW10_OFFSET_2[idx + 1]`, then reads `POW10_SPLIT_2[p]`.
- `is_lowest_block` uses the same `POW10_OFFSET_2` and `MIN_BLOCK_2` relationship to decide when all later fractional blocks are zero.

The constants selected from this chunk are then passed to `internal::mul_shift_mod_1e9(...)` with `TABLE_SHIFT_CONST == 120` to produce one base-1e9 decimal digit block.

## State And Invariants

This chunk stores immutable compile-time state only.

Important local invariants visible from the surrounding declarations:

- Every row has exactly five `uint64_t` limbs and uses unsigned integer literals with `u` suffixes.
- `POW10_SPLIT` row order is significant because rows are addressed by `POW10_OFFSET[idx] + block_index`, not by named keys.
- `POW10_SPLIT_2` row order is significant because rows are addressed by `POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
- `POW10_SPLIT` row 35331 begins just before the final `POW10_OFFSET` bucket. The last value in `POW10_OFFSET` is 35346, so this chunk includes the last 15 rows before that bucket and all rows from the final bucket through table end.
- `POW10_SPLIT_2` rows 0-2136 cover all offset windows whose starts are below or equal to this range. From the visible `POW10_OFFSET_2` values, this chunk fully covers buckets starting at 0 through 2056 only up to row 2136; the next bucket starts at 2264, so the bucket that starts at 2056 continues into the next chunk.

## Dependencies

Direct dependencies for the declarations are established above this range:

- `hdr/stdint_proxy.h` provides fixed-width integer types such as `uint64_t`, `uint32_t`, and `uint16_t`.
- `<stddef.h>` provides `size_t`.
- `TABLE_SHIFT_CONST`, `IDX_SIZE`, and `MID_INT_SIZE` define the table-mode shape expected by consumers.
- `POW10_OFFSET`, `POW10_OFFSET_2`, and `MIN_BLOCK_2` define how callers map exponent/block pairs into these flat tables.

External consumers visible in this repository:

- `sources/llvm-project/libc/src/__support/float_to_string.h` includes `ryu_long_double_constants.h`.
- `float_to_string.h` reads `POW10_SPLIT` in table mode for positive decimal blocks.
- `float_to_string.h` reads `POW10_SPLIT_2` in table mode for negative decimal blocks and lowest-block detection.
- `sources/llvm-project/libc/src/__support/CMakeLists.txt` lists this header as part of the support target.

## Risks

- Off-by-one mistakes in table generation are high impact. A single inserted, removed, or reordered row shifts every later lookup and can silently corrupt long-double decimal formatting.
- The chunk boundary splits `POW10_SPLIT_2` in the middle of its initializer and in the middle of an offset bucket. Review of this chunk alone cannot prove the `POW10_OFFSET_2` exclusive upper bounds remain valid.
- Because the arrays use deduced lengths, compile-time type checking verifies the five-limb row shape but does not independently verify that `POW10_OFFSET`, `POW10_OFFSET_2`, or `MIN_BLOCK_2` agree with generated row counts.
- The constants are large generated numeric data. Manual edits are difficult to audit semantically and should be treated as generated artifact changes requiring upstream generator or conversion-test validation.
- These constants are only used in table mode. Alternate compile-time modes such as dyadic-float or integer-calculation paths can bypass these rows, so tests must exercise the table-backed long-double path to validate them.

## Unresolved Cross-Chunk References

- The start of `POW10_SPLIT`, its declaration, and rows 0-35330 are outside this chunk.
- The top-level constants and offset tables (`TABLE_SHIFT_CONST`, `IDX_SIZE`, `POW10_OFFSET`, `POW10_OFFSET_2`, `MIN_BLOCK_2`) are outside this chunk but define how every row here is addressed.
- The remainder of `POW10_SPLIT_2`, including rows 2137-84514, its closing brace, and the file's include-guard terminator, are outside this chunk.
- The exact numeric generation method for these constants is not visible in this chunk.
- Correctness depends on `float_to_string.h` lookup formulas and `internal::mul_shift_mod_1e9(...)`, both outside this source range.


### chunk_6b3548aca27e_0016 lines 38098-40696

# Chunk Research: chunk_6b3548aca27e_0016

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 38098-40696

## Scope

This chunk is a data-only middle slice of LLVM libc's long-double Ryu constant header. It lies inside the declaration:

`constexpr uint64_t POW10_SPLIT_2[][5] = { ... }`

The requested range contains 2,599 consecutive table rows. Because `POW10_SPLIT_2` starts at line 35961 with table index 0, this chunk covers table indices 2137 through 4735 inclusive. The chunk begins and ends in the middle of the same initializer list; it does not include the declaration line, the closing brace, the include guard, or any consuming code.

Each visible row has exactly five `uint64_t` limbs, written as unsigned decimal literals with `u` suffixes. Many rows are full-width five-limb constants; periodic rows contain leading zero limbs or very small low limbs, reflecting generated multiprecision values rather than control structure.

## APIs And Data Defined

The API surface exposed by this chunk is a contiguous subset of `POW10_SPLIT_2`, the large lookup table used by the table-driven floating-to-decimal conversion path for long doubles when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` includes this header from `float_to_string.h`.

Related constants defined outside this chunk but required to interpret these rows are:

- `TABLE_SHIFT_CONST = 120`.
- `IDX_SIZE = 128`.
- `MID_INT_SIZE = 256 + 64`, meaning consumers expect 320-bit intermediate integer values.
- `POW10_OFFSET_2[130]`, which maps exponent buckets to ranges in `POW10_SPLIT_2`.
- `MIN_BLOCK_2[130]`, which maps exponent buckets to the first valid decimal block index.

The chunk itself does not introduce named per-row symbols. Consumers reach a row by computing an array index, so any row's semantic identity is positional. For example, an entry at source line `L` in this chunk corresponds to `POW10_SPLIT_2[L - 35961]`.

## Control Flow

There is no executable control flow in this range. Runtime control flow appears in `float_to_string.h`, where the table path computes:

- `idx = -exponent / IDX_SIZE`.
- It rejects a requested decimal block before `MIN_BLOCK_2[idx]`.
- It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
- It rejects `p >= POW10_OFFSET_2[idx + 1]`.
- It loads `val = POW10_SPLIT_2[p]`.

This chunk therefore influences conversion behavior only through the value returned for indices 2137-4735. If the computed `p` lands in this range, the five limbs here feed the later multiply/shift/modulo operation that extracts a base-1e9 decimal block.

The same offset tables are also used by the table-backed `is_lowest_block` and `zero_blocks_after_point` logic. Those functions do not inspect individual limbs, but they depend on the same positional contract between `POW10_OFFSET_2`, `MIN_BLOCK_2`, and the full `POW10_SPLIT_2` table.

## State

The chunk defines immutable compile-time state only:

- A contiguous 320-bit lookup-table segment, represented as five 64-bit words per row.
- Positional table state for long-double negative-power/block calculations.
- Generated numeric constants that must remain exactly aligned with the offset arrays.

There is no mutable state, no static initialization with side effects, no allocation, and no I/O. The values become part of the compiled binary only for configurations that include the mega long-double table.

The visible data has several recurring structural patterns:

- Full five-limb rows such as the first visible entry at line 38098.
- Runs where the first limb, then multiple leading limbs, are zero.
- Small seed-like rows with only low limbs populated, followed by full generated rows.
- Periodic terminal-looking rows such as entries ending with `244140u`, but the chunk continues after them, so these are internal pattern boundaries, not the end of the table.

## Dependencies

Direct dependencies for this header are minimal:

- `hdr/stdint_proxy.h` supplies fixed-width integer typedefs such as `uint64_t`, `uint32_t`, and `uint16_t`.
- `<stddef.h>` supplies `size_t`.
- The include guard `LLVM_LIBC_SRC___SUPPORT_RYU_LONG_DOUBLE_CONSTANTS_H` wraps the full file outside this chunk.

Semantic dependencies are broader:

- `float_to_string.h` includes this header only under `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE`.
- The table must match the Ryu Printf algorithm assumptions documented in `float_to_string.h`.
- `POW10_OFFSET_2` and `MIN_BLOCK_2` define the valid index ranges into `POW10_SPLIT_2`.
- `TABLE_SHIFT_CONST` and `MID_INT_SIZE` define how loaded rows are shifted and multiplied by the floating-point mantissa.
- `UInt<MID_INT_SIZE>` conversion from a five-limb initializer must preserve the table limb ordering expected by `UInt`.

## Risks And Invariants

- Positional integrity is the main invariant. Inserting, deleting, sorting, or wrapping a row incorrectly changes every following `p` lookup.
- Numeric fidelity is critical. A single wrong digit in any literal compiles normally but can produce incorrect decimal output for long-double values whose exponent/block lookup reaches that row.
- The array dimension is inferred for the first axis. The compiler verifies each row has five limbs, but it does not verify that the total row count matches `POW10_OFFSET_2[129]` or that chunk-local boundaries align with exponent buckets.
- This range starts at table index 2137 and ends at 4735, both in the middle of the larger `POW10_SPLIT_2` initializer. Any standalone validation must include neighboring chunks and the offset arrays.
- Large decimal literals use `u` suffixes rather than `ULL`. In this C++ context they are intended to fit `uint64_t`; changing suffixes or types could alter diagnostics or overload behavior in other contexts.
- Many leading-zero rows are intentional sparse high/low limb representations. Cleanup scripts or compression passes must not treat them as missing data.
- Regenerating only this chunk is risky unless the exact same generator and full-table offsets are used, because visible rows are not self-describing.

## Unresolved Cross-Chunk References

- Lines before 38098 contain the start of `POW10_SPLIT_2`, including indices 0-2136 and the declaration line at 35960.
- Lines after 40696 contain the continuation of `POW10_SPLIT_2`, including indices 4736 through the table end at line 120476.
- The header-level constants `POW10_OFFSET_2`, `MIN_BLOCK_2`, `TABLE_SHIFT_CONST`, `IDX_SIZE`, and `MID_INT_SIZE` are defined near the top of the file, outside this chunk.
- The consuming algorithms, including `get_table_negative` table mode, `is_lowest_block`, and `zero_blocks_after_point`, live in `sources/llvm-project/libc/src/__support/float_to_string.h`, outside this source file.
- The generator or proof source for these constants is not visible in the chunk, so correctness must be established against the full generated table and LLVM libc's long-double conversion tests.


### chunk_a398634776c5_0017 lines 40697-43262

# Chunk Research: chunk_a398634776c5_0017

Source: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 40697-43262

## Overview

This chunk is a contiguous middle slice of the generated-looking Ryu long-double decimal conversion table `POW10_SPLIT_2[][5]`. The enclosing declaration begins at line 35960:

```c++
constexpr uint64_t POW10_SPLIT_2[][5] = {
```

Every visible source line in this chunk is one initializer row containing five unsigned integer literals. There are no functions, branches, type definitions, namespace changes, preprocessor directives, or closing braces in the requested range.

Because the first `POW10_SPLIT_2` row is on line 35961, this line range corresponds to table indices `4736` through `7301` inclusive. The chunk starts in the middle of one `POW10_OFFSET_2` segment and ends in the middle of another.

## APIs And Data

- `POW10_SPLIT_2[][5]`: compile-time `uint64_t` table used for negative-exponent long-double decimal block generation when the mega long-double table path is enabled.
- Each row is a 5-limb unsigned integer representation consumed as a `UInt<MID_INT_SIZE>` value, where `MID_INT_SIZE` is defined earlier as `256 + 64`.
- This chunk contains only anonymous table rows. External users do not address these literals by symbol; they compute an index `p` into `POW10_SPLIT_2`.
- Relevant constants outside this chunk:
  - `TABLE_SHIFT_CONST = 120`
  - `IDX_SIZE = 128`
  - `POW10_OFFSET_2[130]`
  - `MIN_BLOCK_2[130]`

The table-index span maps to these `POW10_OFFSET_2` sections:

- Starts at `p = 4736`, inside section `idx = 29`, whose offset is `4582`.
- Covers complete sections `idx = 30` through `idx = 35`.
- Ends at `p = 7301`, inside section `idx = 36`, whose offset is `6941`; section `idx = 37` starts at offset `7318`.

## Control Flow

There is no executable control flow in this header slice. Runtime/control behavior is in consumers, especially `sources/llvm-project/libc/src/__support/float_to_string.h`.

The relevant consumer path is `FloatToString<T>::get_negative_block(int block_index)`. In table mode it:

1. Computes `idx = -exponent / IDX_SIZE`.
2. Returns zero when `block_index < MIN_BLOCK_2[idx]`.
3. Computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
4. Returns zero when `p >= POW10_OFFSET_2[idx + 1]`.
5. Loads `val = POW10_SPLIT_2[p]`.
6. Calls `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)`.

`FloatToString<T>::is_lowest_block(size_t negative_block_index)` uses the same offset arithmetic to decide whether all remaining digits after a negative decimal block are zero.

## State And Invariants

- The state in this chunk is immutable compile-time data.
- The row order is semantically significant because consumers index by `POW10_OFFSET_2`, `MIN_BLOCK_2`, and block number.
- Each initializer must have exactly five `uint64_t`-compatible values. Changing row width would break assignment into the expected multi-limb integer type.
- Zero-leading rows are meaningful; they are part of the limb representation and must not be normalized away by hand.
- The chunk does not expose row count metadata locally; correctness depends on the declaration and offsets from earlier lines and the continuation after line 43262.

## Dependencies

- Header dependencies visible near the top of the file: `hdr/stdint_proxy.h` for fixed-width integer aliases and `<stddef.h>` for `size_t`.
- Build dependency: `src/__support/CMakeLists.txt` lists `ryu_long_double_constants.h`.
- Feature dependency: `float_to_string.h` includes this header under `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE`.
- Consumer dependency: `float_to_string.h` table-mode long-double formatting reads `POW10_SPLIT_2[p]` for negative binary exponents and uses `TABLE_SHIFT_CONST` in the shift calculation.

## Risks

- Off-by-one errors are the main risk. This chunk begins at table index `4736`, not at a segment boundary, and ends at `7301`, before the `idx = 37` segment at offset `7318`.
- A single altered literal would silently corrupt decimal output for the corresponding long-double exponent/block combinations.
- Removing or reordering rows would desynchronize `POW10_OFFSET_2` from `POW10_SPLIT_2`, causing wrong block values or out-of-bounds reads.
- The data appears generated. Manual edits are high risk unless they are backed by the table generator or independent verification against Ryu expected values.
- This chunk is not self-validating: array size is inferred, not declared explicitly, so compile-time shape errors may be caught, but semantic offset/table mismatches may only appear in formatting tests.

## Unresolved Cross-Chunk References

- The `POW10_SPLIT_2` declaration and rows `0` through `4735` are before this chunk.
- Rows after `7301`, including the rest of `idx = 36`, all later sections, the closing brace, and the include guard close, are after this chunk.
- `POW10_OFFSET_2` and `MIN_BLOCK_2`, which define the segment boundaries and block-index mapping for this chunk, are earlier in the file.
- The table-generation source or script is not visible in this chunk, so the mathematical provenance of the constants is unresolved here.
- Consumer behavior in `float_to_string.h` determines the exact long-double values that reach these rows; this chunk only exposes the data used after indexing.


### chunk_5ea245be6da3_0018 lines 43263-45828

# Chunk Research: chunk_5ea245be6da3_0018

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`  
Line range: 43263-45828

## Scope

This chunk is a contiguous initializer slice inside the generated-style `constexpr uint64_t POW10_SPLIT_2[][5]` table, whose declaration starts at line 35960. The table belongs to LLVM libc's Ryu/float-to-decimal support for long double conversion.

The requested range contains no declarations, functions, macros, conditionals, namespaces, or comments. It is pure compile-time data: 2,566 rows, each row made of five unsigned 64-bit integer literals. The slice starts mid-table at line 43263 and ends mid-table at line 45828, so both its semantic beginning and ending depend on adjacent chunks.

## APIs and Data Surface

The exposed API surface is the `POW10_SPLIT_2` constant table. Each row has the shape:

```cpp
{ limb0, limb1, limb2, limb3, limb4 }
```

The consumer treats each row as a `UInt<MID_INT_SIZE>` value, where this header defines `MID_INT_SIZE` as `256 + 64`, matching the five 64-bit limbs. The table is used with:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `POW10_OFFSET_2[130]`
- `MIN_BLOCK_2[130]`

Within this chunk, the table-relative row index range is approximately `p = 7302..9867` because `POW10_SPLIT_2` row 0 begins at line 35961. Mapping that through the visible `POW10_OFFSET_2` boundaries, the slice covers the tail of exponent bucket `idx = 36`, all of buckets `idx = 37..42`, and the beginning of bucket `idx = 43`:

- `idx 36`: rows `7302..7317`, partial bucket; `MIN_BLOCK_2[36] = 150`
- `idx 37`: rows `7318..7704`; `MIN_BLOCK_2[37] = 154`
- `idx 38`: rows `7705..8101`; `MIN_BLOCK_2[38] = 158`
- `idx 39`: rows `8102..8507`; `MIN_BLOCK_2[39] = 163`
- `idx 40`: rows `8508..8924`; `MIN_BLOCK_2[40] = 167`
- `idx 41`: rows `8925..9351`; `MIN_BLOCK_2[41] = 171`
- `idx 42`: rows `9352..9787`; `MIN_BLOCK_2[42] = 176`
- `idx 43`: rows `9788..9867`, partial bucket; `MIN_BLOCK_2[43] = 180`

The numeric rows include many leading-zero patterns at bucket boundaries, for example entries whose first one, two, or three limbs are `0u`. Those are still meaningful table records and are not sparse omissions; the offset arrays decide which rows are addressable for a requested decimal block.

## Control Flow

There is no executable control flow in this chunk. Runtime control flow is supplied by `sources/llvm-project/libc/src/__support/float_to_string.h`.

For the generic `FloatToString<T>` table-mode negative-block path:

1. `get_negative_block(block_index)` runs only when the adjusted binary exponent is negative.
2. It computes `idx = -exponent / IDX_SIZE`.
3. It rejects blocks before the first non-zero decimal block with `block_index < MIN_BLOCK_2[idx]`.
4. It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
5. It rejects blocks beyond the bucket with `p >= POW10_OFFSET_2[idx + 1]`.
6. It loads `val = POW10_SPLIT_2[p]`.
7. It computes `shift_amount = TABLE_SHIFT_CONST + (-exponent - pos_exp)`.
8. It calls `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)` to produce the requested 9-digit decimal block.

The table is also referenced by helper routines that use the same `POW10_OFFSET_2`/`MIN_BLOCK_2` indexing scheme to decide whether a negative decimal block is known-zero or the lowest non-zero block.

## State Represented

The chunk represents precomputed split powers needed to render binary floating-point values into base-10 digit blocks. It is immutable compile-time state, not mutable program state.

Conceptually, each five-limb row stores a scaled 320-bit reciprocal/power-of-ten-related multiplier for a specific `(idx, decimal block)` pair in the negative-exponent side of conversion. The exact mathematical generation formula is outside this chunk, but the visible consumer shows that the row is multiplied by the long double mantissa and shifted to isolate one `1e9` digit block.

The state is partitioned by coarse exponent buckets of size 128 (`IDX_SIZE`). `POW10_OFFSET_2` gives each bucket's first row in `POW10_SPLIT_2`; `MIN_BLOCK_2` gives the first decimal block in that bucket that can be non-zero. This chunk is a middle section of that bucketed data.

## Dependencies

Direct compile-time dependencies visible in this file:

- `hdr/stdint_proxy.h` for fixed-width integer aliases such as `uint64_t`.
- `<stddef.h>` for `size_t`.
- The surrounding constants in the same header: `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, `POW10_OFFSET_2`, and `MIN_BLOCK_2`.

Runtime/algorithmic dependencies are outside this header:

- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header for long double table mode.
- `FloatToString<T>::get_negative_block`, `is_lowest_block`, and `zero_blocks_after_point` depend on `POW10_SPLIT_2` staying aligned with `POW10_OFFSET_2` and `MIN_BLOCK_2`.
- `internal::mul_shift_mod_1e9` consumes the selected row as a multi-limb integer multiplier.
- `fputil::FPBits<T>` supplies the explicit exponent and mantissa that determine the table bucket and shift amount.
- Build selection macros affect whether this table is used. Integer-calculation or dyadic-float modes can compute replacement values instead of loading from `POW10_SPLIT_2`; table mode relies on these rows.

## Risks and Edge Cases

- Boundary incompleteness: line 43263 starts after the beginning of `POW10_SPLIT_2` and after the beginning of bucket `idx = 36`; line 45828 stops inside bucket `idx = 43`.
- Offset alignment risk: any insertion, deletion, or reordering of rows in this chunk would silently corrupt every later `POW10_OFFSET_2` lookup unless the offset table were regenerated consistently.
- Numeric integrity risk: the literals are opaque generated constants. A single wrong digit or limb can compile cleanly and only appear as incorrect decimal output for a narrow long double exponent/block range.
- Width assumptions: every row must remain five `uint64_t` limbs to match `UInt<MID_INT_SIZE>` and the `POW10_SPLIT_2[][5]` declaration. Shorter or wider rows would either fail compilation or change the intended multiplier layout.
- Leading-zero rows are valid: rows with leading `0u` limbs must not be treated as missing data or removed by cleanup tooling.
- Bucket-edge behavior is sensitive: the rows around `p = 7317/7318`, `7704/7705`, `8101/8102`, `8507/8508`, `8924/8925`, `9351/9352`, and `9787/9788` line up exactly with `POW10_OFFSET_2` bucket transitions.
- Table-mode coverage depends on compile options. If `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`, or no-table options are selected, this chunk may be compiled but not used on the hot conversion path.

## Unresolved Cross-Chunk References

- The declaration of `POW10_SPLIT_2[][5]` begins at line 35960, far before this chunk.
- The start of bucket `idx = 36` is before this range at row `p = 6941`; this chunk only covers its rows `p = 7302..7317`.
- Bucket `idx = 43` continues after this range through row `p = 10233`; this chunk only covers its rows `p = 9788..9867`.
- Earlier constants `POW10_OFFSET_2` and `MIN_BLOCK_2` define the indexing contract but are outside the requested line range.
- The mathematical generator or provenance for the `POW10_SPLIT_2` values is not visible in this chunk.
- `float_to_string.h` supplies all executable behavior for selecting and using these rows; this header slice alone does not show call sites, conversion formatting policy, or tests.


### chunk_53346bd06c51_0019 lines 45829-48371

# Chunk Research: chunk_53346bd06c51_0019

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 45829-48371

## Scope

This chunk is a contiguous data-only slice of the generated Ryu long-double constants header. It is inside the `constexpr uint64_t POW10_SPLIT_2[][5]` table, whose declaration starts at line 35960. The requested lines contain 2,543 complete initializer rows and no declarations, comments, preprocessor directives, functions, branches, or closing syntax.

Each visible row has the shape `{a, b, c, d, e}`, with all five elements written as unsigned integer literals. The first four fields are 64-bit limbs for a precomputed multiword integer used by the long-double float-to-decimal conversion path; the fifth field is also stored in `uint64_t` but is visibly much smaller in this chunk, with a maximum observed value of `3905696u`.

Relative to the start of `POW10_SPLIT_2`, this chunk covers table element indexes 9868 through 12410 inclusive. Through `POW10_OFFSET_2`, those rows overlap negative-exponent coarse indexes 43 through 48:

- `idx 43`: rows 9868-10233, continuing a section that began before this chunk; `MIN_BLOCK_2[43] == 180`.
- `idx 44`: rows 10234-10689; `MIN_BLOCK_2[44] == 184`.
- `idx 45`: rows 10690-11156; `MIN_BLOCK_2[45] == 188`.
- `idx 46`: rows 11157-11632; `MIN_BLOCK_2[46] == 193`.
- `idx 47`: rows 11633-12118; `MIN_BLOCK_2[47] == 197`.
- `idx 48`: rows 12119-12410, continuing past the end of this chunk; `MIN_BLOCK_2[48] == 201`.

## APIs And Data Defined

- No new C++ API is declared in this range. The exported symbol affected by the chunk is the surrounding `constexpr uint64_t POW10_SPLIT_2[][5]` array.
- The array is part of the public-in-header implementation data included by `src/__support/float_to_string.h`.
- The table row width is fixed by `MID_INT_SIZE == 256 + 64`, so consumers can assign each row into `UInt<MID_INT_SIZE>` without dynamic allocation or parsing.
- The chunk's rows are indexed only through array position. There are no local names for individual rows, so insertion, deletion, or reordering is a semantic change even if every literal remains well-formed.
- The relevant index metadata lives outside the chunk in `POW10_OFFSET_2[130]` and `MIN_BLOCK_2[130]`; this slice cannot be interpreted safely without those arrays.

## Control Flow

There is no direct runtime control flow in this chunk. It is compile-time data consumed by the table-mode path of `FloatToString::get_negative_block` in `float_to_string.h`.

The visible consuming flow is:

1. For negative binary exponents, `get_negative_block` computes `idx = -exponent / IDX_SIZE`, where long-double constants use `IDX_SIZE == 128`.
2. It rejects requested decimal blocks below `MIN_BLOCK_2[idx]`.
3. It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
4. It rejects `p >= POW10_OFFSET_2[idx + 1]`.
5. It loads `val = POW10_SPLIT_2[p]`.
6. It multiplies the long-double mantissa by the selected precomputed value via `internal::mul_shift_mod_1e9`, using `TABLE_SHIFT_CONST == 120`.

This means the chunk influences decimal digit generation for long double values whose negative-exponent table lookup lands in absolute `POW10_SPLIT_2` indexes 9868-12410.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its values become static compile-time data in every translation unit that includes this header, subject to normal `constexpr` and header inclusion behavior.
- Runtime state affected by consumers is the generated decimal block value returned from `get_negative_block`; an incorrect row can produce wrong digits while leaving control flow, bounds checks, and compilation intact.
- Because lookup is positional, state correctness depends on the row count before this chunk and after this chunk as much as on the literals inside this range.
- The table is used only in the default table mode. Alternative compile-time modes guarded by `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT` or `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC` compute equivalent values instead of loading `POW10_SPLIT_2`.

## Dependencies

- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header and reads `POW10_SPLIT_2` in `get_negative_block`.
- The lookup depends on constants declared earlier in the same file: `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, `POW10_OFFSET_2`, and `MIN_BLOCK_2`.
- Arithmetic consumers depend on support types and helpers from the float-to-string implementation, especially `UInt<MID_INT_SIZE>` and `internal::mul_shift_mod_1e9`.
- The constants are generated by `sources/llvm-project/libc/utils/mathtools/ryu_tablegen.py`; its `print_negative_table_for_idx` loop emits `POW10_SPLIT_2`.
- The header depends on `hdr/stdint_proxy.h` for fixed-width integer types and `<stddef.h>` for `size_t`.

## Risks And Invariants

- The central invariant is exact generated-table fidelity. Changing any literal can silently alter formatted long-double output.
- Row count and row order are API-significant. A single inserted or removed row shifts all subsequent `POW10_SPLIT_2[p]` lookups relative to `POW10_OFFSET_2`.
- Chunk boundaries are not table-section boundaries. The first visible row is in the middle of `idx 43`, and the final visible row is in the middle of `idx 48`.
- `POW10_OFFSET_2`, `MIN_BLOCK_2`, and `POW10_SPLIT_2` must remain synchronized. Updating one without regenerating the others risks wrong block selection or an out-of-range access.
- The literals are unsigned and must remain representable in `uint64_t`; validators should still treat the fifth limb as part of the five-limb row, not as a separate metadata field.
- Manual edits are especially risky because nearby rows look structurally identical. Formatting tools or generators must preserve the exact five-element initializer shape.
- Chunk-local tests cannot prove semantic correctness; they can only check syntax, row width, and gross bounds. Correctness requires comparison to the generator or known-good conversion outputs.

## Unresolved Cross-Chunk References

- The declaration of `POW10_SPLIT_2`, the start of the table, and earlier rows 0-9867 are outside this chunk.
- The continuation of the `idx 48` section, all later negative-exponent sections, the closing `};`, and the header `#endif` are outside this chunk.
- The full mapping from long-double exponent ranges to this chunk's rows depends on surrounding `float_to_string.h` template parameters and call sites outside this source range.
- The positive-exponent table `POW10_SPLIT` and earlier metadata arrays are outside the requested range but are part of the same generated constants contract.
- The generator's mathematical derivation and any external oracle data for Ryu constants are outside this chunk; this report infers table role from the local declaration, generator script, and visible consumer.


### chunk_0e2f263129ab_0020 lines 48372-50915

# Chunk Research: chunk_0e2f263129ab_0020

Source: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 48372-50915

## Scope

This chunk is a contiguous slice of the `constexpr uint64_t POW10_SPLIT_2[][5]` initializer declared earlier in the same header. It contains 2,544 table rows, all five-limb unsigned integer literals, covering `POW10_SPLIT_2` entries approximately `p = 12411..14954` because the first row of `POW10_SPLIT_2` is at line 35961.

Each row has the shape:

```cpp
{ limb0, limb1, limb2, limb3, limb4 },
```

The first four limbs are full `uint64_t` words and the fifth limb is a smaller high limb. The values are precomputed decimal-power split constants for long-double float-to-string conversion.

## APIs And Data Contracts

The visible API contribution is data-only:

- `POW10_SPLIT_2[][5]`: a compile-time lookup table of 320-bit values represented as five `uint64_t` limbs.
- The table is paired with `POW10_OFFSET_2[130]` and `MIN_BLOCK_2[130]`, declared above this chunk.
- The consumer treats one table row as a `UInt<MID_INT_SIZE>` value, where `MID_INT_SIZE` is `(256 + 64)`.

This chunk has no function definitions, type definitions, macros, or runtime statements. Its public behavior is entirely determined by positional correctness: every row must remain in the exact order expected by `POW10_OFFSET_2` indexing.

## Control Flow

There is no local control flow in this chunk. Control flow is imposed by consumers in `sources/llvm-project/libc/src/__support/float_to_string.h`.

For negative decimal blocks in table mode, the consumer computes:

```cpp
idx = -exponent / IDX_SIZE;
p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx];
val = POW10_SPLIT_2[p];
```

The same offset relationship is used to determine whether a negative block is the lowest non-zero block. Therefore, this chunk participates in the table-mode branch only after range guards have accepted the block index.

## State And Invariants

The chunk is immutable compile-time state. Important invariants visible from nearby declarations and consumers:

- `IDX_SIZE` is `128`, so offset groups correspond to exponent buckets of 128.
- `TABLE_SHIFT_CONST` is `120`, used by consumers when shifting the table value against the mantissa.
- `MID_INT_SIZE` is 320 bits, matching the five 64-bit limbs per row.
- `POW10_OFFSET_2` defines packed ranges in `POW10_SPLIT_2`; this chunk crosses several such ranges.

Approximate offset coverage for this chunk:

- Begins at `p = 12411`, inside `idx = 48` (`POW10_OFFSET_2[48] = 12119`, next offset `12615`).
- Fully contains offset groups `idx = 49..52`.
- Ends at `p = 14954`, inside `idx = 53` (`POW10_OFFSET_2[53] = 14700`, next offset `15245`).

This means both chunk boundaries split logical exponent groups. Rows before line 48372 and after line 50915 are required to reconstruct complete table segments for `idx = 48` and `idx = 53`.

## Dependencies

Internal dependencies:

- `hdr/stdint_proxy.h` supplies fixed-width integer types such as `uint64_t`.
- `<stddef.h>` supplies `size_t` used by nearby constants.
- `POW10_OFFSET_2` maps exponent bucket plus block offset to the flattened `POW10_SPLIT_2` index.
- `MIN_BLOCK_2` defines the minimum non-zero block for each exponent bucket.
- `TABLE_SHIFT_CONST`, `IDX_SIZE`, and `MID_INT_SIZE` define consumer interpretation.

External consumers:

- `float_to_string.h` uses `POW10_SPLIT_2[p]` in table mode for negative exponent block extraction.
- `float_to_string.h` uses `MIN_BLOCK_2` and `POW10_OFFSET_2` to skip guaranteed-zero blocks and detect when remaining lower blocks are zero.

## Risks

- Positional corruption is the main risk. Inserting, deleting, reordering, or changing any row shifts all later `p` indices and silently breaks decimal conversion.
- Boundary risk is high because this chunk starts and ends mid-table and mid-offset-group. Validation cannot be local to this chunk alone.
- Numeric literal edits are hard to review manually; a single digit error in any limb can produce rare conversion mismatches for only certain long-double exponents and block indices.
- The unsized array declaration `POW10_SPLIT_2[][5]` relies on initializer count matching the offset metadata. The compiler verifies row shape, but not semantic correspondence to `POW10_OFFSET_2`.
- The `u` suffix is used on very large literals. Type interpretation depends on fixed-width assignment into `uint64_t`; malformed literals could produce compile-time diagnostics or unintended type behavior.

## Unresolved Cross-Chunk References

- The declaration start and earlier entries of `POW10_SPLIT_2` are outside this chunk, so the table name and first index are inferred from surrounding context.
- `POW10_OFFSET_2` and `MIN_BLOCK_2` are outside this line range but are required to map these rows to exponent/block semantics.
- The consumer logic in `float_to_string.h` is outside this source file; this chunk only exposes the constants it indexes.
- The generation method for these constants is not visible in the chunk. Any regeneration or correctness proof must come from generator scripts, upstream LLVM history, or tests outside this chunk.
- Complete logical groups for `idx = 48` and `idx = 53` span adjacent chunks.


### chunk_79596af220c3_0021 lines 50916-53450

# Chunk Research: chunk_79596af220c3_0021

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`  
Line range: 50916-53450

## Scope

This chunk is a middle segment of the `constexpr uint64_t POW10_SPLIT_2[][5]` table in `ryu_long_double_constants.h`. The table declaration begins at line 35960, and its first data row is line 35961, so this slice covers `POW10_SPLIT_2` rows approximately 14955 through 17489 inclusive.

The chunk contains only comma-separated five-limb unsigned integer initializer rows. It does not define new functions, classes, macros, namespaces, includes, or conditional compilation blocks. It is one contiguous data-only portion of a much larger precomputed constants table used by LLVM libc's long-double Ryu float-to-string conversion path.

## APIs And Exports

- The API surface is the existing header-level `POW10_SPLIT_2` constant array, declared outside this chunk as `constexpr uint64_t POW10_SPLIT_2[][5]`.
- Each visible row has five `uint64_t`-compatible unsigned literals with `u` suffixes. The first four positions commonly hold 64-bit limbs, and the fifth position holds a smaller high limb or packed residual value, still stored in `uint64_t`.
- This chunk contributes rows to the array but does not independently name them. Consumers access these constants by computed array index rather than by a per-row symbol.
- The chunk inherits related table metadata from earlier lines in the same header: `TABLE_SHIFT_CONST`, `IDX_SIZE`, `POW10_OFFSET_2`, and `MIN_BLOCK_2`.

## Control Flow

There is no executable control flow in this line range. The only structural flow is compile-time aggregate initialization:

1. Continue the already-open `POW10_SPLIT_2` array initializer from previous chunks.
2. Emit 2535 consecutive five-limb rows.
3. Leave the initializer open for the following chunk at line 53451 and beyond.

Runtime control flow appears in consumers, especially `sources/llvm-project/libc/src/__support/float_to_string.h`. In table mode for negative decimal blocks, that code computes:

- `idx` from the negative binary exponent bucket,
- a table row index `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`,
- a bounds check against `POW10_OFFSET_2[idx + 1]`,
- and then reads `val = POW10_SPLIT_2[p]`.

This chunk may be reached whenever the computed `p` falls within rows 14955-17489.

## State And Data Model

The state in this chunk is precomputed conversion data. It is static, immutable, and available at compile time through a `constexpr` array.

Important data properties visible in the chunk:

- Fixed row width: every row has exactly five unsigned integer entries.
- Fixed limb order: rows are consumed as `UInt<MID_INT_SIZE>`-like multiword values by the float-to-string implementation. The chunk itself does not document endianness, but consumers treat the row as a multi-limb integer object.
- Dense indexing: no row labels or comments exist inside the chunk, so semantic identity is determined only by row position relative to `POW10_OFFSET_2` and `MIN_BLOCK_2`.
- Opaque numeric generation: values appear generated rather than hand-authored. Most rows contain four full-width limbs and one smaller high limb, with occasional small or zero-like high limbs depending on the represented power segment.

Because the row index is implicit, inserting, deleting, or reordering a single line would shift all subsequent constants and corrupt lookups without changing the C++ type.

## Dependencies

This chunk depends on surrounding declarations in `ryu_long_double_constants.h`:

- `#include "hdr/stdint_proxy.h"` for fixed-width integer types.
- `<stddef.h>` for `size_t` used by header constants.
- `TABLE_SHIFT_CONST`, used by table-mode conversion after a row is loaded.
- `POW10_OFFSET_2[130]`, which maps exponent buckets to start offsets in `POW10_SPLIT_2`.
- `MIN_BLOCK_2[130]`, which shifts requested negative decimal block indices into the table's dense row numbering.
- The opening `POW10_SPLIT_2` declaration at line 35960 and the eventual closing brace near the end of the file.

Direct known consumers are in `sources/llvm-project/libc/src/__support/float_to_string.h`, where `POW10_SPLIT_2` is used unless `LIBC_COPT_FLOAT_TO_STR_NO_TABLE` or integer/dyadic calculation modes bypass table lookup. The same consumer also uses `POW10_OFFSET_2` to determine whether all remaining negative blocks are zero in `is_lowest_block`.

## Risks And Fragility

- Positional coupling is the main risk. `POW10_OFFSET_2` stores absolute offsets into `POW10_SPLIT_2`; a row count change anywhere before or inside this chunk invalidates downstream lookups.
- The data is correctness-critical for decimal rendering. A single wrong limb can produce incorrect digits for selected long-double values while leaving most tests unaffected.
- The values are opaque generated constants. There are no local comments, checksums, row labels, or static assertions in this chunk to verify generation provenance or row count.
- Array bounds safety depends on the consumer's `p >= POW10_OFFSET_2[idx + 1]` check and on `idx` being valid for `POW10_OFFSET_2`. This chunk cannot establish those invariants.
- The header uses unsized `POW10_SPLIT_2[][5]`. The compiler verifies row width but not the expected total length against the final offset table entry.
- Manual formatting changes that preserve syntax can still break generated-table review workflows if they alter one-row-per-line structure or introduce non-generated edits.
- Build configuration affects whether this table is used. Table-mode bugs in this chunk may be hidden when libc is built with no-table, integer-calculation, or dyadic-float calculation options.

## Unresolved Cross-Chunk References

- The beginning of `POW10_SPLIT_2` and rows before index 14955 are in earlier chunks. They are needed to validate that the derived row index for line 50916 is continuous.
- Rows after index 17489 continue at line 53451 in the next chunk. The next chunk is needed to verify that the initializer remains syntactically continuous.
- The closing brace of `POW10_SPLIT_2` is far below this chunk, near the end of the file. This chunk alone cannot confirm total array length or final offset consistency with `POW10_OFFSET_2[129]`.
- The exact mathematical generator for these five-limb constants is not present in this slice. Cross-file or upstream-generation research is required to map individual rows to decimal exponent ranges.
- Consumer behavior in `float_to_string.h` is referenced but not fully analyzed here. In particular, `FloatToString` template parameters, `BLOCK_SIZE`, `FRACTION_LEN`, `mul_shift_mod_1e9`, and the representation of `UInt<MID_INT_SIZE>` determine how each row's limbs are interpreted.


### chunk_c75aedaaad14_0022 lines 53451-55994

# Chunk Research: chunk_c75aedaaad14_0022

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 53451-55994

## Scope

This chunk is a contiguous data slice inside the `constexpr uint64_t POW10_SPLIT_2[][5]` table. It contains 2,544 initializer rows and no declarations beyond the already-open table. Counting from the first data row of `POW10_SPLIT_2`, this range covers table elements approximately `POW10_SPLIT_2[17490]` through `POW10_SPLIT_2[20033]`.

The table belongs to LLVM libc's long-double float-to-decimal support. Each row has five unsigned 64-bit limbs, representing a precomputed multi-limb integer used by Ryu-style decimal digit extraction for negative binary exponents when table mode is enabled. This chunk starts and ends in the middle of the table, so it is not syntactically standalone.

## APIs And Data Defined

- No functions, classes, templates, macros, namespaces, include guards, or new symbols are introduced in this line range.
- The only API surface visible here is the continued population of `POW10_SPLIT_2`, declared earlier as `constexpr uint64_t POW10_SPLIT_2[][5]`.
- Every visible row has the shape `{limb0, limb1, limb2, limb3, limb4}` with `u`-suffixed integer literals.
- Many rows have leading zero limbs in bursts, for example `{0u, ...}`, `{0u, 0u, ...}`, or `{0u, 0u, 0u, ...}`. These are data-dependent sparse high/low limb patterns, not control markers.
- The fifth limb is often much smaller than 64 bits in this table slice. That is consistent with the table storing a bounded 320-bit intermediate value using five `uint64_t` limbs.

## Control Flow

There is no direct control flow in this chunk. It is compile-time constant data.

The consuming control path is in `sources/llvm-project/libc/src/__support/float_to_string.h` under the table-mode branch for negative exponent conversion:

1. The caller has a binary floating-point exponent and a requested decimal block index after the decimal point.
2. `idx` is derived from `-exponent / IDX_SIZE`, where the long-double constants use `IDX_SIZE = 128`.
3. If `block_index < MIN_BLOCK_2[idx]`, the requested block is known to be zero and lookup is skipped.
4. Otherwise `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]` selects an entry in `POW10_SPLIT_2`.
5. If `p >= POW10_OFFSET_2[idx + 1]`, later digits are known zero and lookup is skipped.
6. Otherwise `val = POW10_SPLIT_2[p]` loads one five-limb table row, and the conversion path uses it with `mul_shift_mod_1e9` to compute a base-1e9 decimal block.

This chunk therefore affects runtime behavior only through the numeric contents at selected `p` indices.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes by itself.
- The rows become static compile-time data in translation units that include `float_to_string.h` through `ryu_long_double_constants.h`.
- Runtime state affected by consumers is decimal output generation for long-double values, especially blocks after the decimal point for negative binary exponents.
- Correctness depends on positional indexing. The row values are meaningful only at their exact offsets relative to `POW10_OFFSET_2` and `MIN_BLOCK_2`; inserting, deleting, reordering, or editing a row changes which precomputed power is returned for later conversions.
- The table is used as an immutable lookup cache. It trades binary size and compile-time constant storage for avoiding dynamic large-integer power calculations in the default table mode.

## Dependencies

- `hdr/stdint_proxy.h` supplies the fixed-width integer aliases used by the header, including `uint64_t`.
- `<stddef.h>` supplies `size_t` for table-related constants declared earlier in the file.
- Earlier declarations in this same header define `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, `POW10_OFFSET_2`, and `MIN_BLOCK_2`; those constants define how consumers map exponent/block pairs into this table.
- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header for long-double-specialized formatting when long double is not treated as plain float64 or double-double and specialization is not disabled.
- `float_to_string.h` also has fallback calculation modes controlled by `LIBC_COPT_FLOAT_TO_STR_NO_TABLE`, `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, and `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`; this chunk is relevant when the table branch is compiled.
- The loaded row is consumed as a `UInt<MID_INT_SIZE>`-compatible multi-limb value and passed into internal arithmetic helpers such as `mul_shift_mod_1e9`.

## Risks And Invariants

- The primary invariant is exact generated-data fidelity. A single changed literal can produce incorrect decimal digits for a narrow long-double exponent/block combination without causing a compile error.
- Row count and row order are part of the contract. `POW10_OFFSET_2` stores absolute offsets into `POW10_SPLIT_2`, so chunk-local insertion or deletion shifts every subsequent lookup.
- The five-limb width must remain stable. Consumers expect each row to fit the declared `[5]` element type and the long-double `MID_INT_SIZE = 320` arithmetic path.
- The `u` suffixes and `uint64_t` declaration are important for unsigned constant typing. Values exceed signed 64-bit range in many rows.
- The table is very large, so manual edits are hard to review. Regeneration or checksum-style comparison against the authoritative generator is safer than hand-modifying individual rows.
- Boundary-only review cannot prove the table is complete because this chunk starts after the table declaration and ends before the closing brace.
- Tests that cover ordinary decimal formatting may not hit this exact `p` range. High-magnitude or very small long-double values may be needed to exercise rows in this chunk.

## Unresolved Cross-Chunk References

- The declaration of `POW10_SPLIT_2` is earlier at line 35960, outside this chunk.
- The closing rows and terminating `};` for `POW10_SPLIT_2` are far later at line 120476, outside this chunk.
- The offset arrays `POW10_OFFSET_2` and `MIN_BLOCK_2` are near the top of the file and are required to map this chunk's rows to exponent/block ranges.
- Adjacent chunks contain immediately preceding and following rows. They are required to validate continuity, total row count, and the absence of shifted indices at lines 53450/53451 and 55994/55995.
- The generator or upstream source used to produce these constants is not visible in this chunk, so the mathematical derivation of each literal remains external.


### chunk_7a3b3594b276_0023 lines 55995-58517

# Chunk Research: chunk_7a3b3594b276_0023

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 55995-58517

## Scope

This chunk is a data-only slice of LLVM libc's long-double Ryu/printf constant header. It contains 2,523 initializer rows from the middle of:

```c++
constexpr uint64_t POW10_SPLIT_2[][5] = {
```

The table itself starts at line 35960 and continues until line 120476. This chunk covers table indices 20034-22556, where each index is a five-limb `uint64_t` record used by table-mode floating-point-to-decimal conversion for powers related to negative binary exponents.

The range starts in the middle of offset group `idx == 62`, includes all rows for groups `idx == 63` and `idx == 64`, and ends in the middle of group `idx == 65`:

- `idx == 62`: table range 19970-20604, chunk-visible subrange 20034-20604, exponent bucket `-7936`
- `idx == 63`: table range 20605-21250, fully visible, exponent bucket `-8064`
- `idx == 64`: table range 21251-21905, fully visible, exponent bucket `-8192`
- `idx == 65`: table range 21906-22570, chunk-visible subrange 21906-22556, exponent bucket `-8320`

## APIs And Data Defined

- This chunk contributes rows to the public constexpr table `POW10_SPLIT_2`, declared as `uint64_t[][5]`.
- No new function, class, macro, namespace, type alias, include, guard, or named constant begins in this line range.
- Each row has exactly five unsigned integer literals. The first four limbs are usually full-width 64-bit chunks; the fifth limb is generally much smaller and appears to carry the high residual bits for the fixed-width integer used by the conversion table.
- The rows are consumed as complete `UInt<MID_INT_SIZE>` values, with `MID_INT_SIZE` defined earlier in the same header as `(256 + 64)`.
- The surrounding long-double header also defines `TABLE_SHIFT_CONST == 120`, `IDX_SIZE == 128`, `POW10_OFFSET_2[130]`, and `MIN_BLOCK_2[130]`. Those arrays provide the indexing contract for this slice but are outside the requested lines.

The visible entries are not self-describing. Their semantic meaning comes from the companion offset arrays:

```c++
p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]
val = POW10_SPLIT_2[p]
```

For this chunk, `MIN_BLOCK_2[62..65]` is `261, 265, 270, 274`, and `POW10_OFFSET_2[62..66]` bounds the visible groups as `19970, 20605, 21251, 21906, 22571`.

## Control Flow

There is no runtime control flow in this chunk. It is a contiguous initializer-list segment.

The relevant consuming control flow is in `sources/llvm-project/libc/src/__support/float_to_string.h` when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` is enabled:

1. `float_to_string.h` includes `ryu_long_double_constants.h`.
2. Long-double conversion computes an exponent bucket with `idx = -exponent / IDX_SIZE`.
3. For a requested negative decimal block, it rejects blocks before `MIN_BLOCK_2[idx]`.
4. It computes table index `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
5. It rejects `p >= POW10_OFFSET_2[idx + 1]` as all-zero trailing output.
6. It loads `POW10_SPLIT_2[p]` and passes the value to `mul_shift_mod_1e9` with a shift derived from `TABLE_SHIFT_CONST`.

For rows in this chunk, that means execution reaches these entries only for negative-exponent long-double decimal block extraction in table mode, and only when the selected `idx` is 62, 63, 64, or 65.

## State And Data Effects

- The chunk has no mutable state and performs no I/O, allocation, branching, or arithmetic by itself.
- It increases compile-time and binary data size through a large `constexpr` lookup table.
- The data affects decimal digits emitted by long-double formatting. A single corrupted literal can produce wrong digit blocks for a narrow range of long-double values and requested decimal block positions.
- Rows with leading zero limbs appear near the end of the requested range, starting at line 58511. These are still valid table entries; zero low limbs are part of the generated multi-limb representation and should not be treated as missing data.
- Because rows are selected by numeric index rather than named symbol, insertion, deletion, or reordering in this chunk would shift all later `p` mappings unless `POW10_OFFSET_2` is regenerated consistently.

## Dependencies

- Depends on `hdr/stdint_proxy.h` for fixed-width integer types and `<stddef.h>` for `size_t`, both included at the top of the header outside this chunk.
- Depends on earlier constants in the same file: `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, `POW10_OFFSET_2`, and `MIN_BLOCK_2`.
- Consumed by `sources/llvm-project/libc/src/__support/float_to_string.h` under `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE`.
- Runtime arithmetic consumers include `UInt<MID_INT_SIZE>`, `internal::mul_shift_mod_1e9`, and long-double `FloatToString` block-generation paths in `float_to_string.h`.
- The data is parallel in purpose to the smaller `POW10_SPLIT_2` table in `sources/llvm-project/libc/src/__support/ryu_constants.h`, but this long-double table uses five limbs and much larger offset ranges.

## Risks And Invariants

- Row shape is an invariant: every initializer must contain exactly five unsigned integer constants compatible with `uint64_t`.
- Index continuity is critical. The first visible row is table index 20034, not a standalone subtable element.
- The chunk boundaries cut through generated groups. Earlier rows for `idx == 62` and later rows for `idx == 65` are outside this report.
- `POW10_OFFSET_2` must remain monotonic and aligned with the physical row order. For this chunk, offsets 19970, 20605, 21251, 21906, and 22571 must continue to bracket the relevant groups.
- `MIN_BLOCK_2` must stay aligned with the same `idx` values. If `MIN_BLOCK_2[62..65]` changes without regenerating the rows, `block_index` maps to the wrong power split.
- The fifth limb values are small relative to `uint64_t`, but they are still part of a 320-bit representation. Narrowing or changing the declared table width would be unsafe.
- Most build tests would only catch syntax or type errors. Numeric corruption requires formatting tests that exercise long-double values whose negative exponent buckets land in 62-65.
- Manual edits are high risk. This appears generated and should be regenerated from the upstream table generator or source constants rather than hand-maintained.

## Unresolved Cross-Chunk References

- The table declaration, header guard, includes, and companion indexing constants are before line 55995.
- Rows for `POW10_SPLIT_2` indices 19970-20033, the beginning of `idx == 62`, are immediately before this chunk.
- Rows for `POW10_SPLIT_2` indices 22557-22570, the remainder of `idx == 65`, are immediately after this chunk.
- The closing brace of `POW10_SPLIT_2` is far after this chunk at line 120476.
- The exact generator or proof source for these numeric constants is not visible in this chunk.
- The report cannot validate numeric correctness of the 2,523 constants from local structure alone; correctness depends on the external Ryu table-generation process and cross-checking with long-double formatting tests.


### chunk_6146b141d651_0024 lines 58518-61048

# Chunk Research: chunk_6146b141d651_0024

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 58518-61048

## Scope

This chunk is a contiguous middle slice of the `constexpr uint64_t POW10_SPLIT_2[][5]` initializer in `ryu_long_double_constants.h`. It contains 2,531 table rows and no declarations outside the already-open array initializer. Each visible row is a five-limb `uint64_t` aggregate used as precomputed data for LLVM libc's long-double Ryu/float-to-string table mode.

The range starts at table entry `POW10_SPLIT_2[22558]` if entries are counted one-based, or index `22557` zero-based, and ends at one-based entry `25088`, zero-based index `25087`. The chunk is inside the negative-power-of-ten split table that begins at line 35960; it does not include the array declaration or the closing brace.

## APIs And Data Defined

No callable APIs, functions, classes, templates, macros, or new named objects are defined in this line range. The exported API surface is the surrounding header-level constant:

- `POW10_SPLIT_2[][5]`: an anonymous-length `constexpr uint64_t` table whose elements are five 64-bit limbs.

The chunk contributes data entries to that table only. Representative rows show several expected limb shapes:

- Rows with leading zero limbs, such as the opening sequence `{0u, 0u, ...}`, where only higher limbs carry meaningful split-table data.
- Rows with all five limbs populated, which make up most of the chunk.
- Rows whose fifth limb is a relatively small integer, commonly below four million, matching the bounded high limb of a 320-bit split value.

The table is coordinated with header constants defined outside this chunk:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `MID_INT_SIZE = 256 + 64`
- `POW10_OFFSET_2[130]`
- `MIN_BLOCK_2[130]`

For this chunk's zero-based `POW10_SPLIT_2` positions, `POW10_OFFSET_2` maps the visible data into negative-exponent table groups roughly spanning `idx` 65 through `idx` 69. The first visible table index belongs to a group that began before this chunk, and the final visible index belongs to a group that continues after this chunk.

## Control Flow

There is no direct control flow in this chunk: no branches, loops, calls, or conditionals appear in the requested lines.

The relevant external lookup flow is in `sources/llvm-project/libc/src/__support/float_to_string.h`, in table mode for negative binary exponents:

1. `get_negative_block` computes `idx = -exponent / IDX_SIZE`.
2. It returns zero early when `block_index < MIN_BLOCK_2[idx]`.
3. It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
4. It returns zero when `p >= POW10_OFFSET_2[idx + 1]`.
5. Otherwise it loads `val = POW10_SPLIT_2[p]`.
6. It multiplies and shifts the mantissa with `mul_shift_mod_1e9(mantissa, val, shift_amount)`.

The companion `is_lowest_block` and `zero_blocks_after_point` helpers also use `POW10_OFFSET_2` and `MIN_BLOCK_2` to decide whether later decimal blocks are all zero and how many leading zero blocks follow the decimal point.

## State And Side Effects

The chunk itself has no mutable state and no runtime side effects. It contributes compile-time constant data in a header guarded by `LLVM_LIBC_SRC___SUPPORT_RYU_LONG_DOUBLE_CONSTANTS_H`.

When included by float-to-string code, these rows become part of the immutable state used to format long double values. Any single literal participates in deterministic decimal digit extraction for a specific negative-exponent/block range. Because the table is `constexpr`, consumers can use it in constant-evaluable code paths where the surrounding template and build configuration allow.

The data is precision-sensitive. Each row's five limbs together represent one precomputed multi-limb integer; the semantics are not independently visible from this chunk and are defined by the generator/math that produced the full table.

## Dependencies

This chunk depends on declarations and surrounding data outside the requested range:

- The array declaration at line 35960: `constexpr uint64_t POW10_SPLIT_2[][5] = {`.
- `hdr/stdint_proxy.h` and `<stddef.h>` for fixed-width integer and size types.
- `POW10_OFFSET_2` and `MIN_BLOCK_2`, which map exponent/block groups to ranges inside `POW10_SPLIT_2`.
- `TABLE_SHIFT_CONST`, `IDX_SIZE`, and `MID_INT_SIZE`, which must agree with the table generation parameters.
- `float_to_string.h`, especially negative-exponent table-mode logic that indexes this table and consumes rows as `UInt<MID_INT_SIZE>` values.

The table shape mirrors `sources/llvm-project/libc/src/__support/ryu_constants.h` for smaller floating-point formats, but this long-double table uses five 64-bit limbs and a larger `IDX_SIZE`.

## Risks And Invariants

- The chunk begins and ends inside an array initializer, so it cannot be understood or validated as standalone C++ syntax.
- Off-by-one errors in row numbering are high risk. The visible range corresponds to `POW10_SPLIT_2` zero-based indices 22557-25087, while external comments or scripts may count table entries one-based.
- `POW10_OFFSET_2` boundaries do not align with this chunk. The first visible group starts before line 58518, and the last visible group continues after line 61048.
- Every row must contain exactly five unsigned integer literals. Changing the limb count would break aggregate initialization and the expected `UInt<MID_INT_SIZE>` width.
- Numeric literal corruption can compile successfully while producing incorrect decimal output for only a narrow long-double exponent/block range, making defects hard to detect with casual tests.
- The table-mode code assumes `p` is guarded by `POW10_OFFSET_2[idx + 1]`. Any mismatch between offsets, `MIN_BLOCK_2`, and the physical table length risks out-of-bounds access or incorrect zero-block decisions.
- The first visible rows have zero leading limbs by design. These should not be treated as redundant padding without checking the generator and offset mapping.
- Build configurations using `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`, or `LIBC_COPT_FLOAT_TO_STR_NO_TABLE` may bypass this table in some paths, so coverage needs to exercise table mode specifically.

## Unresolved Cross-Chunk References

- The array declaration and earlier `POW10_SPLIT_2` rows are outside this chunk; they are needed to confirm complete table ownership, indexing origin, and exact group starts.
- The previous chunk contains the beginning of the `idx` 65 table group that this chunk enters partway through.
- The next chunk contains the continuation of the `idx` 69 table group after zero-based index 25087.
- The closing brace and any later declarations in `ryu_long_double_constants.h` are outside this chunk.
- The generator or source of truth for these precomputed constants is not visible here, so the mathematical meaning of individual five-limb rows cannot be independently derived from this chunk alone.
- Tests or call sites that exercise the affected long-double exponent ranges are outside this file and are needed to verify behavior for this slice.


### chunk_d27d5da7c09b_0025 lines 61049-63580

# Chunk Research: chunk_d27d5da7c09b_0025

Source: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 61049-63580

## Scope

This chunk is a contiguous slice of the generated `constexpr uint64_t POW10_SPLIT_2[][5]` table declared earlier in `ryu_long_double_constants.h` at line 35960. The table stores 320-bit entries as five little-endian 64-bit limbs for the table-backed Ryu printf conversion path for long double / 128-bit floating point formatting.

The requested line range contains only initializer rows, with no declarations, functions, macros, namespace boundaries, or preprocessor branches. The rows are part of the negative-exponent power-of-ten table used for digits after the decimal point.

## APIs And Data Surface

- Provides entries in `POW10_SPLIT_2`, whose element type is `uint64_t[5]`.
- Depends on the file-level constants:
  - `TABLE_SHIFT_CONST = 120`
  - `IDX_SIZE = 128`
  - `MID_INT_SIZE = 256 + 64`, matching the five-limb row width.
- Is indexed indirectly through:
  - `POW10_OFFSET_2[130]`
  - `MIN_BLOCK_2[130]`
- This chunk corresponds to `POW10_SPLIT_2` table positions `25088..27619` inclusive, assuming the first `POW10_SPLIT_2` row at source line 35961 is table position 0.

Visible offset coverage:

- `idx = 69`: positions `25088..25330`, a partial tail of offset range `24626..25330`; effective negative `block_index` range `753..995`.
- `idx = 70`: positions `25331..26045`, full offset range; effective negative `block_index` range `295..1009`.
- `idx = 71`: positions `26046..26769`, full offset range; effective negative `block_index` range `300..1023`.
- `idx = 72`: positions `26770..27504`, full offset range; effective negative `block_index` range `304..1038`.
- `idx = 73`: positions `27505..27619`, a partial head of offset range `27505..28249`; effective negative `block_index` range `308..422`.

## Control Flow

There is no local control flow in this chunk. Runtime control flow enters this data from `float_to_string.h` table mode in `FloatToString<...>::get_negative_block`:

1. For negative binary exponents, compute `idx = -exponent / IDX_SIZE`.
2. Return zero early when `block_index < MIN_BLOCK_2[idx]`.
3. Compute `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
4. Return zero early when `p >= POW10_OFFSET_2[idx + 1]`.
5. Load `val = POW10_SPLIT_2[p]`.
6. Pass `val` to `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)` to produce one base-1e9 decimal block.

The same offset calculation appears in `is_lowest_block`, which uses `POW10_OFFSET_2[idx + 1]` to decide whether later negative blocks are known zero.

## State And Invariants

- The table is immutable compile-time state.
- Each row must have exactly five limbs to satisfy `UInt<MID_INT_SIZE>` construction and the declared array shape.
- The entries in this chunk must remain aligned with `POW10_OFFSET_2` and `MIN_BLOCK_2`; a single insertion, deletion, or row corruption changes decimal output for a range of negative exponents.
- The first four limbs commonly span the low 256 bits, while the fifth limb is bounded by the generated modulus for the 320-bit intermediate. The visible fifth-limb values are small relative to 64 bits and include values around `200019u` through `3709254u`, consistent with generated fixed-point residues rather than arbitrary runtime state.
- The chunk begins and ends in the middle of logical `idx` ranges; correctness depends on adjacent chunks preserving the preceding rows for `idx = 69` and following rows for `idx = 73`.

## Dependencies

- Header dependencies visible in this file: `hdr/stdint_proxy.h` for fixed-width integer types and `<stddef.h>` for `size_t`.
- Generated by the algorithm in `sources/llvm-project/libc/utils/mathtools/ryu_tablegen.py`, using the 128-bit-float settings:
  - `CONSTANT = 120`
  - `IDX_SIZE = 128`
  - `MANT_WIDTH = 112`
  - `EXP_WIDTH = 15`
  - `MID_INT_SIZE = 256 + 64`
- Runtime consumers are in `sources/llvm-project/libc/src/__support/float_to_string.h`, specifically the table-backed path selected when the no-table/int-calc/dyadic alternatives are not active.

## Risks

- Manual edits are high risk: the values are generated residues used in exact decimal formatting, and local visual inspection cannot validate them.
- Off-by-one errors around `POW10_OFFSET_2[idx]`, `POW10_OFFSET_2[idx + 1]`, and `MIN_BLOCK_2[idx]` would either read the wrong row or incorrectly suppress nonzero decimal blocks.
- Because this chunk covers partial logical ranges at both boundaries, merged research must verify continuity with the previous and next chunks before making claims about complete `idx = 69` or `idx = 73` coverage.
- Build modes that bypass the table may not exercise this data, so tests must include the table-backed conversion path to validate these rows.
- The table is very large; accidental formatting or generation drift can increase compile time, binary size, or make diffs difficult to audit even when the code still compiles.

## Unresolved Cross-Chunk References

- The declaration of `POW10_SPLIT_2` starts before this chunk at line 35960.
- The closing brace for `POW10_SPLIT_2`, later declarations, and file include guard close after this chunk.
- Rows before line 61049 complete the first part of `idx = 69`.
- Rows after line 63580 complete the remaining part of `idx = 73`.
- Full validation requires comparing the complete generated table against `ryu_tablegen.py` output or existing upstream constants, not just this slice.


### chunk_812cbbda2573_0026 lines 63581-66101

# Chunk Research: chunk_812cbbda2573_0026

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 63581-66101

## Scope

This chunk is a middle slice of the generated-style LLVM libc long-double Ryu constants header. The requested range lies entirely inside the `constexpr uint64_t POW10_SPLIT_2[][5]` initializer, which starts at line 35960 and continues beyond line 66101.

The chunk contains only table initializer rows. There are no function bodies, classes, templates, macros, branches, loops, comments, namespace changes, or declaration boundaries in this range. Each visible line is one five-limb `uint64_t` entry for the negative-power long-double lookup table used by table-mode floating-point-to-decimal conversion.

## APIs And Data Defined

- This chunk does not introduce a new API symbol. It contributes rows to the already-open global header constant `POW10_SPLIT_2`.
- `POW10_SPLIT_2` has element type `uint64_t[5]`. The five limbs match the file-level `MID_INT_SIZE = 320`, so each row encodes a 320-bit precomputed integer fragment.
- The chunk begins at table row text `{16965796776239300463u, 10810692635572727366u, 12662056540092936991u, 17313433327290679458u, 993534u}` on line 63581.
- The chunk ends at table row text `{15681379800086351767u, 7120682302565980725u, 6495280748959328576u, 236336535888598094u, 1075681u}` on line 66101.
- All entries use unsigned integer literals with `u` suffixes. Several first-four limb values exceed 32-bit range, so the surrounding `uint64_t` element type is required for correct representation.
- The fifth limb is typically much smaller than the first four limbs in this slice, consistent with the high limb of a bounded 320-bit value.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is controlled by consumers that index into the completed table.

The relevant consumer path is in `sources/llvm-project/libc/src/__support/float_to_string.h`:

- In table mode, `get_negative_block()` computes `idx = -exponent / IDX_SIZE`, rejects blocks below `MIN_BLOCK_2[idx]`, computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`, checks `p` against `POW10_OFFSET_2[idx + 1]`, then reads `POW10_SPLIT_2[p]`.
- The selected five-limb table row is used with `TABLE_SHIFT_CONST` to compute decimal block digits through `internal::mul_shift_mod_1e9()`.
- `is_lowest_block()` uses the same offset/min-block relationship to decide whether lower fractional decimal blocks are guaranteed zero.
- `zero_blocks_after_point()` can use `MIN_BLOCK_2[-exponent / IDX_SIZE]` for long-double formatting when the mega long-double table configuration is enabled.

This chunk therefore affects negative-exponent, after-the-decimal-point digit generation for long double conversions, but only through data lookup.

## State And Ownership

- The visible data is immutable `constexpr` table content with static storage duration as part of the included header.
- The chunk owns no mutable state, performs no writes, and has no initialization side effects.
- Ordering is part of the data contract. The entries are meaningful only at their exact positions in the full `POW10_SPLIT_2` array because consumers derive indices through `POW10_OFFSET_2` and `MIN_BLOCK_2`.
- The range is not independently syntactically valid C++; it relies on earlier chunks for the declaration and later chunks for continuation and closure.

## Dependencies

- Direct declaration dependencies are outside this chunk:
  - `uint64_t` is provided by `hdr/stdint_proxy.h`.
  - `MID_INT_SIZE`, `TABLE_SHIFT_CONST`, `IDX_SIZE`, `POW10_OFFSET_2`, and `MIN_BLOCK_2` are declared near the top of the same header.
- Main consumer dependency:
  - `float_to_string.h` includes `ryu_long_double_constants.h` and reads `POW10_SPLIT_2` under the long-double table path.
- Generation dependency:
  - `sources/llvm-project/libc/utils/mathtools/ryu_tablegen.py` contains generator logic that prints `POW10_SPLIT_2[][MID_INT_SIZE / 64]`, plus matching `POW10_OFFSET_2` and `MIN_BLOCK_2` arrays. This chunk appears to be generated output from that table layout.
- Build dependency:
  - `sources/llvm-project/libc/src/__support/CMakeLists.txt` lists `ryu_long_double_constants.h` as a support header.

## Risks And Invariants

- Numeric fidelity is the primary risk. A single wrong limb in this chunk can compile cleanly but produce incorrect decimal digits for specific long double values and exponents.
- Positional integrity is critical. Inserting, removing, or reordering any row would shift all later `p` indices and break the relationship with `POW10_OFFSET_2`.
- The five-limb width must remain synchronized with `MID_INT_SIZE = 320` and consumer integer operations. Changing the table shape without changing consumers would be an ABI/API-level header break.
- Boundary edits are risky because the chunk starts and ends in the middle of the initializer. Missing commas or malformed rows in adjacent chunks would affect this chunk's syntactic validity.
- Manual review cannot validate the mathematical correctness of the constants locally; verification requires regenerating the table or testing conversions that exercise these exact indices.
- Because this is a large header-resident table, compile-time and binary-size impact depends on whether the mega long-double table mode includes and ODR-uses these constants.

## Unresolved Cross-Chunk References

- The opening declaration for `POW10_SPLIT_2` is at line 35960, outside this chunk.
- Lines 1-58 define the include guard, type includes, sizing constants, and offset/min-block arrays that explain how consumers address this table.
- Lines 66102 and later continue the same `POW10_SPLIT_2` initializer. The array closure and final include-guard closure are far outside this chunk.
- The exact exponent bucket and decimal block range represented by these rows cannot be determined from this chunk alone; it requires counting the row offset from the start of `POW10_SPLIT_2` and mapping through `POW10_OFFSET_2` and `MIN_BLOCK_2`.
- Runtime rounding behavior and formatting decisions are implemented in `float_to_string.h` and downstream printf/stdlib conversion code, not in this constants slice.


### chunk_8b3964fa6357_0027 lines 66102-68623

# Chunk Research: chunk_8b3964fa6357_0027

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 66102-68623

## Chunk Role

This chunk is a contiguous middle slice of the `constexpr uint64_t POW10_SPLIT_2[][5]` initializer declared earlier in `ryu_long_double_constants.h` at line 35960. It contains data rows only: each line initializes one five-limb unsigned integer entry used by LLVM libc's long-double Ryu/float-to-string table mode for negative binary exponents.

The first line in this chunk corresponds to `POW10_SPLIT_2[30141]`, computed from the table start at line 35961. The last line corresponds to `POW10_SPLIT_2[32662]`. The row shape is uniform:

- four 64-bit limbs in decimal `uint64_t` literal form
- one smaller high limb in the fifth slot, still stored as `uint64_t`
- a trailing comma, because the surrounding table continues after this chunk

## APIs and Data Exposed

This chunk does not declare functions, classes, macros, or standalone symbols. Its visible API contribution is the continuation of the header-level `POW10_SPLIT_2` constant table.

The table is consumed indirectly through inclusion of this constants header by `sources/llvm-project/libc/src/__support/float_to_string.h`. In table mode, `FloatToString::get_negative_block` derives an index `p` and performs:

```cpp
val = POW10_SPLIT_2[p];
```

The related metadata arrays that make entries in this chunk addressable are declared before the table:

- `IDX_SIZE = 128`, so each metadata index covers a group of 128 binary exponents.
- `TABLE_SHIFT_CONST = 120`, used with the selected table entry when shifting/multiplying.
- `MID_INT_SIZE = 320`, matching the five 64-bit limbs in each table row.
- `POW10_OFFSET_2[130]`, giving the start offset in `POW10_SPLIT_2` for each negative-exponent group.
- `MIN_BLOCK_2[130]`, giving the first nonzero decimal block for each negative-exponent group.

The chunk's row interval crosses these `POW10_OFFSET_2` bands:

- rows 30141-30542: tail of metadata index 80, where `POW10_OFFSET_2[80] = 29768` and `POW10_OFFSET_2[81] = 30543`
- rows 30543-31327: all of metadata index 81
- rows 31328-32121: all of metadata index 82
- rows 32122-32662: beginning of metadata index 83, which continues beyond this chunk to `POW10_OFFSET_2[84] = 32926`

## Control Flow

There is no executable control flow inside lines 66102-68623. Runtime control flow enters this data through `float_to_string.h` when formatting a negative-exponent long double and table mode is enabled.

The relevant consumer flow is:

1. `get_negative_block(block_index)` runs only when `exponent < 0`.
2. It computes `idx = -exponent / IDX_SIZE`.
3. It returns zero early when `block_index < MIN_BLOCK_2[idx]`.
4. It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
5. It returns zero early when `p >= POW10_OFFSET_2[idx + 1]`.
6. Otherwise it loads `POW10_SPLIT_2[p]` and passes that multi-limb value to `internal::mul_shift_mod_1e9`.

`is_lowest_block` and `zero_blocks_after_point` also depend on the same `POW10_OFFSET_2` and `MIN_BLOCK_2` metadata, so the row ranges represented in this chunk are part of both digit extraction and termination/zero-block decisions.

## State and Invariants

The chunk is immutable compile-time state. It has no mutable variables and no side effects.

Important invariants visible from this chunk and its surrounding declarations:

- Every initializer must have exactly five elements to match `POW10_SPLIT_2[][5]`.
- All literals are unsigned decimal constants with a `u` suffix and must fit in `uint64_t`.
- Entry order is semantic. The table is indexed by computed offsets, not by named keys.
- The table must remain consistent with `POW10_OFFSET_2` and `MIN_BLOCK_2`; an inserted, deleted, or reordered row would shift every following computed lookup.
- Because `MID_INT_SIZE` is 320 bits, consumers expect each row to represent a five-limb integer suitable for `UInt<320>` construction/assignment.

## Dependencies

Direct dependencies for the declarations around this chunk are:

- `hdr/stdint_proxy.h` for fixed-width integer typedefs such as `uint64_t`, `uint32_t`, and `uint16_t`
- `<stddef.h>` for `size_t`

Downstream dependencies and consumers include:

- `sources/llvm-project/libc/src/__support/float_to_string.h`, which uses `POW10_SPLIT_2`, `POW10_OFFSET_2`, `MIN_BLOCK_2`, `IDX_SIZE`, `TABLE_SHIFT_CONST`, and `MID_INT_SIZE`
- LLVM libc integer helpers such as `UInt<MID_INT_SIZE>` and `internal::mul_shift_mod_1e9`
- compile-time configuration macros in the consumer path; this table is used only outside `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`, and `LIBC_COPT_FLOAT_TO_STR_NO_TABLE` alternatives

## Risks

The main risk is data integrity rather than local logic. A single incorrect limb can cause wrong decimal digits for a narrow set of long-double values with negative exponents. Because the entries are dense generated constants, manual review cannot easily validate numerical correctness by inspection.

Other risks:

- Off-by-one alignment errors between this table and `POW10_OFFSET_2` would silently load the wrong 320-bit constant.
- The chunk starts and ends mid-band/mid-table, so validation requires adjacent chunks to confirm no row is missing or duplicated at boundaries.
- The fifth limb often contains values well below 64 bits but is still part of the 320-bit representation; treating it as metadata instead of a limb would be incorrect.
- Header size and compile-time memory pressure are substantial because this is a very large `constexpr` array.
- The data path is compile-configuration sensitive; alternate calculation modes may bypass this table, hiding defects unless table-mode tests are run.

## Unresolved Cross-Chunk References

This chunk relies on declarations outside the requested line range:

- the opening declaration of `POW10_SPLIT_2[][5]` at line 35960
- `POW10_OFFSET_2`, `MIN_BLOCK_2`, `IDX_SIZE`, `TABLE_SHIFT_CONST`, and `MID_INT_SIZE` near the top of the file
- the preceding rows before `POW10_SPLIT_2[30141]`, especially rows in metadata index 80
- the following rows after `POW10_SPLIT_2[32662]`, because metadata index 83 continues through row 32925
- the final closure of the `POW10_SPLIT_2` initializer and include guard later in the file
- consumer semantics in `float_to_string.h`, especially negative-block indexing and lowest-block detection



### chunk_3bca902d901a_0028 lines 68624-71146

# Chunk Research: chunk_3bca902d901a_0028

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 68624-71146

## Scope

This chunk is a contiguous middle slice of the `constexpr uint64_t POW10_SPLIT_2[][5]` table declared earlier in the same header at line 35960. The chunk contains 2,523 array rows, corresponding to table-relative indices 32663 through 35185 if line 35961 is treated as `POW10_SPLIT_2[0]`. Each row is a five-limb unsigned initializer:

```cpp
{ limb0, limb1, limb2, limb3, limb4 },
```

The visible span begins at line 68624 with an ordinary row already inside the table and ends at line 71146 with another ordinary row; both boundaries are mid-table and rely on neighboring chunks for syntactic completion of the array.

## APIs And Data Exposed

The source file exports compile-time constants used by LLVM libc's floating-point-to-decimal conversion path:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `MID_INT_SIZE = 320`
- `POW10_OFFSET[]`
- `POW10_OFFSET_2[130]`
- `MIN_BLOCK_2[130]`
- `POW10_SPLIT[][5]`
- `POW10_SPLIT_2[][5]`

This chunk contributes only data rows to `POW10_SPLIT_2`. It introduces no new declarations, functions, types, macros, namespaces, or include dependencies. The row type is inherited from the table declaration: five `uint64_t` values per row.

## Control Flow

There is no local executable control flow in this chunk. Runtime behavior comes from consumers indexing into `POW10_SPLIT_2`.

The visible consumer in `sources/llvm-project/libc/src/__support/float_to_string.h` is the table-mode negative-exponent path. It computes:

- `idx = -exponent / IDX_SIZE`
- rejects blocks before `MIN_BLOCK_2[idx]`
- computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`
- rejects `p >= POW10_OFFSET_2[idx + 1]`
- loads `val = POW10_SPLIT_2[p]`
- feeds `val` to `internal::mul_shift_mod_1e9(...)`

Thus rows in this chunk are reached only through offset-table arithmetic driven by the binary exponent and requested decimal block. This chunk itself has no branching, but any incorrect row affects the digit block produced for the corresponding `p` range.

## State And Invariants

The chunk is immutable `constexpr` data. Important invariants visible or implied by the surrounding declarations are:

- Every row must have exactly five `uint64_t` limbs to match `POW10_SPLIT_2[][5]` and `UInt<MID_INT_SIZE>` use with `MID_INT_SIZE == 320`.
- Values use `u` suffixes and must fit within unsigned 64-bit integer literal semantics.
- Row order is semantically significant because consumers index by computed offset, not by key or metadata.
- The table must remain consistent with `POW10_OFFSET_2` and `MIN_BLOCK_2`; those arrays define which `p` values are valid for each exponent bucket.
- The chunk starts and ends inside the array body, so its correctness depends on previous and following chunks preserving commas, row count, and declaration closure.

## Dependencies

Direct dependencies from the enclosing header:

- `hdr/stdint_proxy.h` supplies fixed-width integer typedefs such as `uint64_t`, `uint32_t`, and `uint16_t`.
- `<stddef.h>` supplies `size_t`.

Functional dependencies in consumers:

- `float_to_string.h` includes this header and uses `POW10_SPLIT_2` in table mode unless calculation-only options are selected.
- The table rows are copied into `UInt<MID_INT_SIZE>` and used by `internal::mul_shift_mod_1e9` to compute base-1e9 decimal digit blocks.
- `POW10_OFFSET_2` and `MIN_BLOCK_2` are coupled to the row positions in this table and must be researched with adjacent file chunks for full validation.

## Risks

- Data corruption risk is high: a single wrong limb can silently produce incorrect decimal output for long double values in a narrow exponent/block region.
- Off-by-one or dropped-row edits are especially dangerous because `POW10_SPLIT_2` is position-addressed by `p`; shifting later rows would mis-map many constants.
- The table is large and generated-looking, so manual review is poor at detecting transposed limbs, missing suffixes, or misplaced commas.
- Since this chunk does not include the table declaration or closing brace, syntax validity and total row count cannot be established from this chunk alone.
- Consumers rely on compile-time indexing and fixed limb width. Any row with fewer or more than five values would be a build failure; any numerically wrong but well-formed row would likely require conversion tests or generator regeneration to catch.

## Unresolved Cross-Chunk References

- The generator or mathematical source for `POW10_SPLIT_2` is not visible in this chunk. Adjacent or repository-level research should identify how these constants are produced and validated.
- The table declaration is outside the chunk at line 35960, and the table closing delimiter is outside this chunk after line 71146.
- The mapping from table-relative indices 32663-35185 to exponent buckets depends on `POW10_OFFSET_2`/`MIN_BLOCK_2`, which are declared near the top of the file and must be considered by merged file research.
- The chunk begins immediately after previous rows and continues into following rows; neighboring chunks must confirm no row duplication, omission, or boundary artifact around lines 68623/68624 and 71146/71147.
- Full behavioral coverage depends on `float_to_string.h` specializations and build flags such as table mode versus dyadic-float or integer-calculation modes, which are outside this header chunk.


### chunk_fb78f709bd8b_0029 lines 71147-73669

# Chunk Research: chunk_fb78f709bd8b_0029

Source: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 71147-73669

## Scope

This chunk is a contiguous data-only slice inside:

```c++
constexpr uint64_t POW10_SPLIT_2[][5] = {
```

The table declaration begins at line 35960. Each line in this chunk is one `uint64_t[5]` initializer. The requested range therefore covers zero-based `POW10_SPLIT_2` table positions 35186 through 37708 inclusive, for 2523 entries.

The visible data starts at line 71147 with:

```c++
{11778121622071309696u, 283138992355883628u, 10766097743655466719u, 16381713531115920369u, 1321595u},
```

and ends at line 73669 with:

```c++
{16401704231853902243u, 7194126416927628225u, 10311783531993764147u, 1951892966218257568u, 3384099u},
```

## APIs And Data Shape

This chunk does not define functions, classes, macros, or callable APIs. Its public surface is its contribution to the `POW10_SPLIT_2` constant array, which is included through this support header by libc floating-point-to-string code.

The row type is fixed by the declaration as five 64-bit unsigned limbs. The rest of the file defines the companion constants:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `MID_INT_SIZE = 256 + 64`, matching the five 64-bit limbs in each row
- `POW10_OFFSET_2[130]`, used to map a negative exponent bucket to a contiguous subrange in `POW10_SPLIT_2`
- `MIN_BLOCK_2[130]`, used to skip leading zero decimal blocks for the same bucket

Using the table declaration line as the base, this chunk covers these `POW10_OFFSET_2` groups:

- `idx = 82`: table positions 35186-35398, the tail of bucket `[34565, 35399)`, decimal block range 968-1180 for this bucket.
- `idx = 83`: table positions 35399-36242, the full bucket `[35399, 36243)`, decimal block range 351-1194.
- `idx = 84`: table positions 36243-37096, the full bucket `[36243, 37097)`, decimal block range 355-1208.
- `idx = 85`: table positions 37097-37708, the beginning of bucket `[37097, 37961)`, decimal block range 360-971.

## Control Flow

There is no local control flow in this chunk. Runtime control flow reaches these rows through table-mode long double conversion in `sources/llvm-project/libc/src/__support/float_to_string.h`.

The relevant consumer path is `FloatToString<...>::get_negative_block(int block_index)` for negative binary exponents:

1. Compute `idx = -exponent / IDX_SIZE`.
2. Return zero if `block_index < MIN_BLOCK_2[idx]`.
3. Compute `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
4. Return zero if `p >= POW10_OFFSET_2[idx + 1]`.
5. Load `val = POW10_SPLIT_2[p]`.
6. Use `val` in `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)` to produce a 9-digit decimal block.

The same offset/min-block relationship is used by `is_lowest_block(size_t negative_block_index)` and `zero_blocks_after_point()` to decide where fractional decimal blocks begin and end.

## State And Invariants

The data is immutable `constexpr` state. It is expected to be generated, not hand-maintained. The generator visible in `sources/llvm-project/libc/utils/mathtools/ryu_tablegen.py` emits `POW10_SPLIT_2` with `MID_INT_SIZE // 64` limbs, which is five limbs for the long double configuration in this header.

Important invariants visible from this chunk and its surrounding declarations:

- Every row must contain exactly five unsigned integer literals.
- Row order is semantically significant because consumers address rows by computed offset, not by named key.
- `POW10_OFFSET_2` values must remain synchronized with the exact row counts emitted for each `idx` bucket.
- `MIN_BLOCK_2[idx]` must remain synchronized with the first meaningful decimal block represented by the bucket.
- The final limb can be much smaller than 64 bits in many rows; this is still part of the five-limb `UInt<MID_INT_SIZE>` representation, not a separate metadata field.

## Dependencies

This chunk depends on the surrounding header for its declaration, namespace/include context, and array syntax. It depends semantically on:

- `hdr/stdint_proxy.h` for fixed-width integer types.
- `<stddef.h>` for `size_t`.
- The generated constants preceding this chunk, especially `POW10_OFFSET_2` and `MIN_BLOCK_2`.
- `float_to_string.h`, which interprets `POW10_SPLIT_2[p]` as a precomputed reciprocal/power table for negative exponent decimal block extraction.
- `ryu_tablegen.py`, which documents and generates the table layout used by this header.

## Risks

The primary risk is silent numeric corruption. A single changed literal, missing row, extra row, or swapped row in this range would compile cleanly but cause incorrect decimal digits for a subset of long double values whose negative exponent bucket and requested block map into positions 35186-37708.

Boundary risk is higher than usual because the chunk starts and ends in the middle of `POW10_SPLIT_2`. The first line is not the start of bucket `idx = 82`, and the last line is not the end of bucket `idx = 85`. Any per-chunk review must avoid assuming local completeness.

The table is very large, so manual review is poor at detecting accidental edits. Validation should rely on regeneration/diffing against `ryu_tablegen.py` output and on float-to-string tests that exercise long double values with large negative effective exponents.

Conditional compilation also affects coverage. These rows are used in table mode; builds using `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`, or no-mega-table long double paths may bypass this exact data.

## Unresolved Cross-Chunk References

- The start of the `POW10_SPLIT_2` declaration is outside this chunk at line 35960.
- The preceding rows for `idx = 82`, positions 34565-35185, are outside this chunk.
- The remaining rows for `idx = 85`, positions 37709-37960, are outside this chunk.
- The closing brace of `POW10_SPLIT_2` and any following namespace/header closure are outside this chunk.
- Full correctness requires cross-checking `POW10_OFFSET_2[82..86]` and `MIN_BLOCK_2[82..85]` against adjacent chunks and generated output.


### chunk_7c8959d631f6_0030 lines 73670-76194

# Chunk Research: chunk_7c8959d631f6_0030

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 73670-76194

## Scope

This chunk is a middle slice of `POW10_SPLIT_2`, a generated `constexpr uint64_t[][5]` lookup table for LLVM libc's long-double Ryu/float-to-string conversion support. The requested lines contain only numeric initializer rows; there are no declarations, type definitions, functions, preprocessor branches, or comments inside the slice itself.

The chunk covers 2,525 consecutive table rows. Since `POW10_SPLIT_2` starts at line 35960 and its first data row is line 35961, these source lines correspond to table element indices 37,709 through 40,233 inclusive.

## APIs And Data Defined

- The visible API surface is data, not callable code: rows of `POW10_SPLIT_2`.
- Each row has five unsigned integer literals and initializes one `uint64_t[5]` record.
- The table is declared outside this chunk as `constexpr uint64_t POW10_SPLIT_2[][5]`.
- The first four limbs are 64-bit chunks of a precomputed scaled power value. The fifth limb is also stored as `uint64_t` but visible values are much smaller, generally a compact high/shift-related component produced by the table generator.
- The rows are consumed by index `p`, where `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]` in table mode.
- Based on `POW10_OFFSET_2`, this chunk spans the tail of exponent bucket `idx = 85`, all of buckets `86` and `87`, and the beginning of bucket `88`:
  - `idx 85`: offsets 37097-37960, `MIN_BLOCK_2[85] = 360`
  - `idx 86`: offsets 37961-38834, `MIN_BLOCK_2[86] = 364`
  - `idx 87`: offsets 38835-39718, `MIN_BLOCK_2[87] = 368`
  - `idx 88`: offsets 39719-40612, `MIN_BLOCK_2[88] = 372`

## Control Flow

There is no local control flow in this chunk. Runtime behavior is affected indirectly when `float_to_string.h` indexes this table for negative binary exponents in table mode.

The relevant consuming flow visible outside the chunk is:

1. Long-double formatting computes `idx = -exponent / IDX_SIZE`, with `IDX_SIZE = 128` for this constants file.
2. It returns zero early when `block_index < MIN_BLOCK_2[idx]`.
3. It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
4. It returns zero when `p >= POW10_OFFSET_2[idx + 1]`.
5. Otherwise it loads `val = POW10_SPLIT_2[p]` and uses that value in `mul_shift_mod_1e9`.

This chunk supplies part of step 5 for table indices 37,709-40,233.

## State And Data Effects

- The chunk defines immutable compile-time data only.
- It performs no reads, writes, allocation, synchronization, I/O, or mutation.
- State is represented structurally by row order. The line number and offset are semantically meaningful because callers do positional lookup rather than symbolic lookup per row.
- The chunk's data contributes decimal block extraction for negative powers used while formatting long-double values.
- Rows with leading zero limbs or trailing zero limbs are intentional sparse/high-limb representations and should not be removed or normalized unless the generator and all offsets are updated consistently.

## Dependencies

- Depends on `hdr/stdint_proxy.h` for fixed-width integer types and `<stddef.h>` for `size_t`, included near the top of the file.
- Depends on the surrounding constants in this same header:
  - `TABLE_SHIFT_CONST = 120`
  - `IDX_SIZE = 128`
  - `MID_INT_SIZE = 256 + 64`
  - `POW10_OFFSET_2[130]`
  - `MIN_BLOCK_2[130]`
- Runtime consumers are in `sources/llvm-project/libc/src/__support/float_to_string.h`, especially the table-mode negative-exponent path that indexes `POW10_SPLIT_2`.
- Correctness depends on the generator or source data that produced this large constants table; that generator is not visible in the requested slice.
- Neighboring chunks provide the declaration of `POW10_SPLIT_2`, previous and following rows, and the closing brace of the table.

## Risks And Invariants

- Row ordering is an ABI-like invariant for the formatter. Inserting, deleting, or reordering any row changes every later positional lookup unless `POW10_OFFSET_2` is regenerated.
- Each row must contain exactly five `uint64_t`-compatible unsigned literals. A missing literal or extra literal would either fail compilation or corrupt table shape.
- Literal suffixes are consistently unsigned (`u`). Changing signedness or narrowing assumptions could introduce warnings or platform-dependent interpretation for values above signed 64-bit range.
- The chunk starts and ends in the middle of `POW10_SPLIT_2`; validating bucket completeness requires adjacent chunks.
- Off-by-one mistakes in `POW10_OFFSET_2`, `MIN_BLOCK_2`, or chunk row counts can silently return the wrong decimal block for long-double formatting.
- Because this is precomputed numerical data, many wrong values will still compile and may only appear as rare formatting inaccuracies for specific long-double exponents and block indices.
- The consuming code assumes `p` is guarded by `POW10_OFFSET_2[idx + 1]`; any mismatch between offset metadata and actual table length risks out-of-bounds access or incorrect zero-block decisions.

## Unresolved Cross-Chunk References

- The declaration and beginning of `POW10_SPLIT_2` are outside this range at line 35960.
- The table rows immediately before index 37,709, including the start of bucket `idx = 85`, are in earlier chunks.
- The table rows immediately after index 40,233, including the rest of bucket `idx = 88`, are in later chunks.
- The final table extent, closing brace, include guard close, and any total-row validation are outside this chunk.
- The generation process and mathematical proof tying each five-limb value to Ryu long-double conversion are not present in this file slice.


### chunk_8ab9727d2e7f_0031 lines 76195-78717

# Chunk Research: chunk_8ab9727d2e7f_0031

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 76195-78717

## Scope

This chunk is a contiguous middle segment of the generated `constexpr uint64_t POW10_SPLIT_2[][5]` table. It contains only initializer rows, each with five unsigned integer limbs:

```cpp
{limb0, limb1, limb2, limb3, limb4},
```

There are no declarations, functions, branches, macros, namespaces, or comments introduced inside this exact range. The surrounding file defines the table and companion indexing metadata used by LLVM libc's Ryu-based long double formatting path.

## APIs and Data Contract

Visible API surface in this chunk:

- No callable APIs are defined here.
- The chunk contributes rows to `POW10_SPLIT_2`, declared earlier as `constexpr uint64_t POW10_SPLIT_2[][5]`.
- Each row is intended to initialize a 320-bit intermediate value because the file defines `MID_INT_SIZE = (256 + 64)`, and the consumer stores selected rows into `UInt<MID_INT_SIZE>`.

The row positions matter more than the row values' local names because the table is accessed by computed index `p`, not by symbolic constants. With the first `POW10_SPLIT_2` initializer at line 35961, this chunk covers table indices:

- `p = 40234` through `p = 42756`, inclusive.
- This is 2523 rows.

Relative to `POW10_OFFSET_2`, the chunk spans:

- Suffix of `idx = 88`: table indices `40234-40612`.
- All of `idx = 89`: table indices `40613-41515`.
- All of `idx = 90`: table indices `41516-42429`.
- Prefix of `idx = 91`: table indices `42430-42756`.

The complete buckets for these nearby indices are defined by `POW10_OFFSET_2` as:

- `POW10_OFFSET_2[88] = 39719`, next offset `40613`.
- `POW10_OFFSET_2[89] = 40613`, next offset `41516`.
- `POW10_OFFSET_2[90] = 41516`, next offset `42430`.
- `POW10_OFFSET_2[91] = 42430`, next offset `43354`.

## Control Flow

This chunk has no local control flow. It participates in control flow only through table lookup in `sources/llvm-project/libc/src/__support/float_to_string.h`.

For negative binary exponents in table mode, `FloatToString::get_negative_block` computes:

```cpp
idx = -exponent / IDX_SIZE;
p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx];
```

Then it returns zero before table access when:

- `block_index < MIN_BLOCK_2[idx]`, meaning the requested decimal block is known zero.
- `p >= POW10_OFFSET_2[idx + 1]`, meaning blocks after the represented range are known zero.

Otherwise, it loads:

```cpp
val = POW10_SPLIT_2[p];
```

and passes `val` to `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)`.

`is_lowest_block` uses the same `POW10_OFFSET_2`/`MIN_BLOCK_2` relationship to decide whether all later negative decimal blocks are zero.

## State and Invariants

The table is immutable compile-time state. Correctness depends on these invariants:

- Every row has exactly five `uint64_t`-sized initializer values.
- Row order is semantically significant and must match `POW10_OFFSET_2` and `MIN_BLOCK_2`.
- The total number of `POW10_SPLIT_2` rows must cover every offset interval referenced by `POW10_OFFSET_2`.
- `IDX_SIZE` is 128 in this long double constants header, so `idx` buckets represent exponent groups of 128.
- `TABLE_SHIFT_CONST` is 120 and must remain consistent with the generated values in this table and with the shift calculation in `float_to_string.h`.

Within this chunk, there are no mutable variables, caches, side effects, allocation, I/O, or error handling.

## Dependencies

Direct file-level dependencies visible from the surrounding header:

- `hdr/stdint_proxy.h` for fixed-width integer aliases such as `uint64_t`, `uint32_t`, and `uint16_t`.
- `<stddef.h>` for `size_t`.

Consumer dependencies visible outside this chunk:

- `float_to_string.h` includes this header.
- `UInt<MID_INT_SIZE>` accepts the five-limb row as a large integer value.
- `internal::mul_shift_mod_1e9` consumes the selected table value to compute a base-1e9 decimal block.
- `POW10_OFFSET_2` and `MIN_BLOCK_2` determine which rows in this chunk are reachable for each negative-exponent bucket.

## Risks

- Off-by-one errors in generated offsets would select the wrong row because `POW10_SPLIT_2` has no self-describing keys.
- Any insertion, deletion, or reordering inside this chunk would silently corrupt decimal conversion for the affected exponent/block ranges unless all offsets were regenerated together.
- A single mistyped limb can cause incorrect long double string conversion only for narrow numeric ranges, making failures hard to detect without targeted formatting tests.
- The table relies on compile-time initialization into a 320-bit internal integer; changing `MID_INT_SIZE`, `TABLE_SHIFT_CONST`, or the consumer's limb interpretation without regenerating the table would break the contract.
- The chunk starts and ends mid-bucket for `idx = 88` and `idx = 91`, so full correctness for those buckets depends on neighboring chunks.

## Unresolved Cross-Chunk References

- The declaration of `POW10_SPLIT_2` appears before this chunk, at line 35960.
- `POW10_OFFSET_2`, `MIN_BLOCK_2`, `TABLE_SHIFT_CONST`, `IDX_SIZE`, and `MID_INT_SIZE` are defined near the top of the file, outside this chunk.
- The remainder of bucket `idx = 88` before `p = 40234` is in an earlier chunk.
- The remainder of bucket `idx = 91` after `p = 42756` is in a later chunk.
- The consuming logic is in `sources/llvm-project/libc/src/__support/float_to_string.h`, especially negative-block table lookup and lowest-block detection.


### chunk_6902cbf969af_0032 lines 78718-81239

# Chunk Research: chunk_6902cbf969af_0032

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 78718-81239

## Scope

This chunk is a contiguous middle slice of the generated `constexpr uint64_t POW10_SPLIT_2[][5]` initializer. The array is declared earlier at line 35960 and is still open after this chunk, so lines 78718-81239 are data rows only, not a complete declaration.

The covered rows map to `POW10_SPLIT_2` indices 42757 through 45278, inclusive, assuming the first initializer row at line 35961 is index 0. The chunk contains 2,522 initializer rows. Each row has exactly five unsigned integer literals and therefore matches the `uint64_t[5]` table element shape used by the consumer code.

## APIs

This chunk defines no callable APIs, classes, macros, or named constants by itself. Its only API surface is as part of the translation-unit-visible header constant:

`constexpr uint64_t POW10_SPLIT_2[][5]`

Because the array has external header visibility and no namespace wrapper in this file, any include of `ryu_long_double_constants.h` can see the complete table once all chunks are assembled. The table is selected by `float_to_string.h` when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` is defined.

## Control Flow

There is no local control flow in this chunk. Runtime behavior enters these rows indirectly through table lookup in `sources/llvm-project/libc/src/__support/float_to_string.h`.

The relevant consumer path is negative decimal block generation:

- `FloatToString` computes a negative exponent index as `idx = -exponent / IDX_SIZE`.
- In table mode, `get_negative_block` rejects blocks before `MIN_BLOCK_2[idx]`.
- It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
- It rejects `p >= POW10_OFFSET_2[idx + 1]`.
- Otherwise it loads `val = POW10_SPLIT_2[p]` and passes that 5-limb value to `internal::mul_shift_mod_1e9`.

The same offset family is also used by `is_lowest_block` to decide whether all later fractional blocks are zero, and `MIN_BLOCK_2` is used by `zero_blocks_after_point` under the mega long double table configuration.

## State And Data Shape

The state in this chunk is immutable compile-time data. There are no writes, side effects, lazy initialization paths, or mutable globals.

Each table entry is a packed 320-bit value represented as five little-array-position `uint64_t` limbs. The first four fields commonly span the full 64-bit range. The fifth field is much smaller in this chunk, generally in the low millions, but it is still stored as `uint64_t` because the table element type is uniform.

The chunk starts at:

`{2842968546297174822u, 9697181516704047621u, 7904257634221934425u, 8146816167328936742u, 1146603u}`

and ends at:

`{15881808519359959207u, 14145754176576962257u, 431724087098122991u, 9517608152477695229u, 2163376u}`

Those rows are not semantically meaningful in isolation; their meaning depends on the offset arrays and on the surrounding table order.

## Dependencies

Local type dependencies come from the header prologue outside this chunk:

- `hdr/stdint_proxy.h` supplies fixed-width integer types such as `uint64_t`.
- `<stddef.h>` supplies `size_t` for other constants in the same header.

Indexing dependencies outside this chunk:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `MID_INT_SIZE = 256 + 64`
- `POW10_OFFSET_2[130]`
- `MIN_BLOCK_2[130]`

Consumer dependencies outside this file:

- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header only under `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE`.
- The table values must fit the `UInt<MID_INT_SIZE>` assignment used by the consumer, with `MID_INT_SIZE` resolving to 320 bits for this long-double mega table.
- `internal::mul_shift_mod_1e9` depends on each row preserving the expected limb order and bit precision.

## Risks

The primary risk is data integrity. A single incorrect literal, missing row, extra row, reordered row, or misplaced comma can silently redirect many later `p` indices to the wrong 320-bit constant. Because `POW10_SPLIT_2` is indexed by offsets computed from `POW10_OFFSET_2` and `MIN_BLOCK_2`, row count and ordering are part of the contract.

This chunk begins and ends in the middle of `POW10_SPLIT_2`, so boundary edits are risky. Line 78718 depends on the previous chunk ending with a comma-separated initializer row, and line 81239 depends on the following chunk continuing the initializer list.

The `u` suffix on very large literals is accepted in context because the target type is `uint64_t`, but the values frequently exceed 32-bit range. Any mechanical regeneration or formatting tool must preserve compile-time unsigned conversion semantics and avoid narrowing through intermediate signed or 32-bit types.

Binary size is an intentional risk of this table family. `float_to_string.h` documents the mega long double table as roughly 5 MB when compiled, trading size for speed.

## Unresolved Cross-Chunk References

The declaration start, include guard, includes, and table constants are outside this chunk. The complete meaning of these rows requires earlier chunks containing `POW10_OFFSET_2`, `MIN_BLOCK_2`, and the start of `POW10_SPLIT_2`.

The array close is outside this chunk. Later chunks must preserve the continuation and final terminator for `POW10_SPLIT_2`; otherwise this chunk is syntactically incomplete.

The generator or proof source for these constants is not visible in this chunk. Validation of numeric correctness requires cross-checking against the generation process, the Ryu Printf algorithm expectations, or existing tests that exercise long double formatting with `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE`.


### chunk_bac5a76df13b_0033 lines 81240-83750

# Chunk Research: chunk_bac5a76df13b_0033

Source: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 81240-83750

## Scope

This chunk is a contiguous middle segment of the generated `constexpr uint64_t POW10_SPLIT_2[][5]` initializer. The table begins at line 35960, so this slice corresponds to table entries roughly `POW10_SPLIT_2[45279]` through `POW10_SPLIT_2[47789]`, inclusive. Each line in the chunk is one five-limb unsigned integer record:

```c++
{limb0, limb1, limb2, limb3, limb4},
```

The chunk contains data only. It does not define functions, classes, macros, or local control-flow constructs.

## APIs And Data Contract

The visible API contribution is part of:

```c++
constexpr uint64_t POW10_SPLIT_2[][5]
```

The consumer treats each row as a fixed-size multiword value used by long-double Ryu formatting in table mode. The surrounding header also defines related indexing metadata:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `POW10_OFFSET_2[130]`
- `MIN_BLOCK_2[130]`

The main consumer visible from this repository is `sources/llvm-project/libc/src/__support/float_to_string.h`, where negative decimal blocks use:

```c++
const uint32_t p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx];
val = POW10_SPLIT_2[p];
```

and lowest-block detection compares the same computed `p` against `POW10_OFFSET_2[idx + 1]`.

Based on `POW10_OFFSET_2`, this chunk spans the table regions associated with offset ranges:

- `idx = 94`: entries starting at offset `45230`; this chunk begins within that region at approximately offset `45279`.
- `idx = 95`: entries `46184` through `47147`.
- `idx = 96`: entries starting at `47148`; this chunk ends before the next boundary at `48121`.

## Control Flow

There is no executable control flow in this chunk. Runtime control flow is external:

1. `float_to_string.h` computes an exponent-derived `idx`.
2. It rejects blocks before `MIN_BLOCK_2[idx]`.
3. It computes a flat table position `p`.
4. It returns zero if `p >= POW10_OFFSET_2[idx + 1]`.
5. Otherwise it loads `POW10_SPLIT_2[p]` and passes the five-limb value into `mul_shift_mod_1e9`.

This chunk only supplies possible `val` rows for step 5.

## State

The chunk is immutable compile-time state. There are no mutable globals or side effects. Important state invariants visible in the rows:

- Every row has exactly five `uint64_t`-typed unsigned literals.
- The first four limbs may occupy the full `uint64_t` range.
- The fifth limb is much smaller in this chunk, generally a bounded high word used as part of the generated split representation.
- Rows are position-sensitive; their meaning depends entirely on their flat index in `POW10_SPLIT_2`.

Because the array has no explicit first dimension, the compiler infers total row count from all chunks of the initializer. Insertions, deletions, reordering, or malformed row arity in this chunk would shift every later table index and break consumers.

## Dependencies

Local dependencies visible from the header:

- `hdr/stdint_proxy.h` provides fixed-width integer aliases such as `uint64_t` and `uint32_t`.
- `<stddef.h>` provides `size_t`.
- `POW10_OFFSET_2` and `MIN_BLOCK_2` define how callers map exponent/block state into this table.

External generation dependency is implied by the file shape: this is generated numeric data for long-double Ryu conversion. The exact mathematical derivation is not visible in this chunk and must be recovered from the generator or adjacent documentation if validation is needed.

## Risks

- Index coupling risk: this slice sits in the middle of `POW10_SPLIT_2`; any row count change silently invalidates all later flat offsets.
- Numeric integrity risk: each literal is opaque generated data. A one-digit typo still compiles but can produce incorrect long-double decimal conversion for a narrow exponent/block range.
- Boundary risk: the chunk starts and ends inside offset regions, not at `POW10_OFFSET_2` group boundaries. Cross-chunk validation is required to confirm complete `idx = 94` and `idx = 96` regions.
- Type risk: literals rely on the `u` suffix and `uint64_t` destination. Values above 32 bits are common; changing the element type or suffix style would be unsafe.
- Testability risk: failures may only appear for specific long-double exponents and negative block indices that map to offsets `45279-47789`.

## Unresolved Cross-Chunk References

- The declaration start and earlier rows of `POW10_SPLIT_2` are outside this chunk, including the exact beginning of the `idx = 94` region at offset `45230`.
- The continuation after line 83750 is outside this chunk, including the rest of the `idx = 96` region through offset `48120`.
- The full `POW10_OFFSET_2`/`MIN_BLOCK_2` validation, total inferred row count, and final closing brace of the array must be checked by neighboring or merged reports.
- The generator or provenance for these constants is not visible in this slice, so this chunk cannot independently prove the mathematical correctness of the five-limb records.


### chunk_df6a66845bbc_0034 lines 83751-86272

# Chunk Research: chunk_df6a66845bbc_0034

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`  
Line range: 83751-86272

## Scope

This chunk is a contiguous data-only slice inside `constexpr uint64_t POW10_SPLIT_2[][5]`, the second large precomputed power-of-10 table in `ryu_long_double_constants.h`. The enclosing declaration begins earlier at line 35960, and this range does not include the table declaration header or terminator. Every visible line is one initializer row with five unsigned integer literals, matching one `uint64_t[5]` entry.

The requested line window contains 2,522 rows. Based on zero-based row position within `POW10_SPLIT_2`, the first visible row is approximately table entry `47790` and the last visible row is approximately entry `50311`. Cross-checking `POW10_OFFSET_2` shows that this spans portions of index groups `96` through `99`: group `96` covers table entries `47148..48120`, group `97` covers `48121..49103`, group `98` covers `49104..50096`, and group `99` covers `50097..51099`.

## APIs And Data Surface

The chunk exports no functions, classes, templates, macros, or named symbols on its own. Its public surface is as part of the header-level `constexpr uint64_t POW10_SPLIT_2[][5]` array.

Each row is a fixed-width representation of a precomputed integer used by Ryu long-double decimal conversion. The five limbs are consumed as a `UInt<MID_INT_SIZE>`-compatible value, where this header defines `MID_INT_SIZE` as `256 + 64`, matching five 64-bit words. The literals use the `u` suffix and are assigned to `uint64_t`; values larger than 32 bits are still accepted because the target element type is `uint64_t`.

There are no local guards, casts, helper aliases, or comments in this chunk. Correct interpretation depends on constants declared outside the chunk:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `MID_INT_SIZE = 320`
- `POW10_OFFSET_2[130]`
- `MIN_BLOCK_2[130]`

## Control Flow

There is no executable control flow in the chunk. Runtime control flow is external and index-driven:

1. `float_to_string.h` computes a negative decimal exponent bucket with `idx = -exponent / IDX_SIZE`.
2. It rejects blocks below `MIN_BLOCK_2[idx]`.
3. It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
4. It rejects `p >= POW10_OFFSET_2[idx + 1]`.
5. It loads `POW10_SPLIT_2[p]` into a multiprecision value and uses it in `mul_shift_mod_1e9`.

For this chunk, rows are reachable when that external `p` falls between roughly `47790` and `50311`. The chunk itself provides no bounds checking; it relies entirely on the offset/min-block metadata and caller-side checks.

## State And Invariants

The state is immutable compile-time data. There are no writes, mutation, synchronization, allocation, or initialization order dependencies beyond normal header inclusion.

Important invariants visible in the chunk:

- Every row has exactly five elements.
- Rows preserve the same limb order as the rest of `POW10_SPLIT_2`.
- The chunk begins and ends in the middle of the table, so both neighboring chunks must preserve comma-separated initializer continuity.
- A short run around lines 85044-85073 contains leading zero limbs and then small low-limb-only values before returning to dense five-limb rows. This is likely a normal sparse/low-magnitude segment for a specific exponent/block transition, not a structural separator.

## Dependencies

Direct header dependencies are inherited from the full file:

- `hdr/stdint_proxy.h` for fixed-width integer types such as `uint64_t`, `uint32_t`, and `uint16_t`.
- `<stddef.h>` for `size_t`.

Functional dependencies are outside this file. `sources/llvm-project/libc/src/__support/float_to_string.h` includes or otherwise uses the constants from either the ordinary Ryu constants header or this long-double variant, and table mode accesses `POW10_SPLIT_2[p]` for negative exponent conversion. The array shape must stay compatible with that consumer's `UInt<MID_INT_SIZE>` construction and arithmetic routines.

## Risks

The main risk is silent numeric corruption. A single changed literal, dropped row, duplicated row, or row-order shift would still compile but could produce incorrect long-double-to-decimal output for the affected exponent/block range.

The second risk is metadata/table drift. Because callers address this table through `POW10_OFFSET_2` and `MIN_BLOCK_2`, any row-count change in this chunk must be reflected in those offset tables and in all later chunks. This chunk spans multiple offset groups, so an insertion or deletion here would desynchronize later groups.

The third risk is partial-edit syntax damage. Since the chunk starts and ends inside a large initializer, changing boundary commas or braces can break compilation in adjacent chunks even if the visible rows remain valid.

There is also a portability/readability risk around literal suffixes: the `u` suffix does not itself force 64-bit width, but C++ selects a type that can hold each decimal literal. Keeping the destination element type as `uint64_t` is therefore part of the intended interpretation.

## Unresolved Cross-Chunk References

The declaration of `POW10_SPLIT_2`, the beginning of the initializer, and the earlier rows are outside this chunk. The final table size, closing braces, and following declarations are also outside this chunk.

The exact generation algorithm for these constants is not visible here. Validation requires cross-checking against the generator or upstream LLVM libc source, not just local syntax inspection.

The mapping from table row `p` to long-double exponent/block behavior depends on `POW10_OFFSET_2`, `MIN_BLOCK_2`, and the caller logic in `float_to_string.h`; only enough surrounding context was inspected to identify this dependency. Whole-file research should merge this chunk with adjacent `POW10_SPLIT_2` chunks to confirm total row count and offset coverage.


### chunk_ba1a94b88f62_0035 lines 86273-88785

# Chunk Research: chunk_ba1a94b88f62_0035

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 86273-88785

## Scope

This chunk is a contiguous data-only slice of the `constexpr uint64_t POW10_SPLIT_2[][5]` table declared earlier in the same header at line 35960. It contains 2,513 initializer rows, each with five unsigned integer literals. There are no functions, classes, branches, macros, namespace transitions, or preprocessor conditionals inside the requested range.

The rows in this line range correspond to zero-based `POW10_SPLIT_2` entries 50312 through 52824, using the first table row at line 35961 as index 0. Cross-referencing `POW10_OFFSET_2` and `MIN_BLOCK_2` shows that this chunk spans:

- The tail of negative-exponent group `idx == 99`: table entries 50312-51099, equivalent to decimal block indexes 635-1422 because `POW10_OFFSET_2[99] == 50097` and `MIN_BLOCK_2[99] == 420`.
- All of negative-exponent group `idx == 100`: table entries 51100-52112, equivalent to block indexes 424-1436 because `POW10_OFFSET_2[100] == 51100` and `MIN_BLOCK_2[100] == 424`.
- The beginning/middle of group `idx == 101`: table entries 52113-52824, equivalent to block indexes 428-1139 because `POW10_OFFSET_2[101] == 52113` and `MIN_BLOCK_2[101] == 428`.

## APIs and Data Surface

The visible API surface is the backing storage for `POW10_SPLIT_2`. The table is included by `float_to_string.h` through `ryu_long_double_constants.h` and is read in the long-double floating-to-decimal conversion path when table mode is active.

Each row has type-compatible shape for `UInt<MID_INT_SIZE>` assignment in the consumer, with `MID_INT_SIZE` defined as `(256 + 64)`. The five `uint64_t` limbs encode precomputed scaled powers used by the Ryu long-double algorithm for negative exponents. This chunk does not expose named entries; access is positional through an index `p`.

## Control Flow

There is no local control flow in this chunk. Runtime control flow is external:

- `FloatToString::get_negative_block` in `sources/llvm-project/libc/src/__support/float_to_string.h` computes `idx = -exponent / IDX_SIZE`, with `IDX_SIZE == 128`.
- It rejects requests where `block_index < MIN_BLOCK_2[idx]`.
- It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
- It returns zero if `p >= POW10_OFFSET_2[idx + 1]`; otherwise it loads `val = POW10_SPLIT_2[p]`.
- The selected five-limb value is passed to `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)`.

`is_lowest_block` repeats the same `p` computation against `POW10_OFFSET_2[idx + 1]` to decide whether later fractional blocks are known zero.

## State and Invariants

The chunk is immutable compile-time state. Correctness depends on positional invariants across three arrays:

- `POW10_OFFSET_2` must delimit the ranges in `POW10_SPLIT_2`.
- `MIN_BLOCK_2` must align each `idx` with the first nonzero decimal block represented in the table.
- Every row must contain exactly five limbs and remain in the same order.

Because this chunk starts and ends in the middle of logical `idx` ranges, it cannot be validated independently by syntax alone. Its first row is a continuation of group `idx == 99`, and its last row is not the end of group `idx == 101`.

## Dependencies

Direct dependencies visible from surrounding file context:

- `hdr/stdint_proxy.h` for fixed-width integer types.
- `<stddef.h>` for `size_t`.
- `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, `POW10_OFFSET_2`, and `MIN_BLOCK_2` from the same header.

External consumers visible from repository search:

- `sources/llvm-project/libc/src/__support/float_to_string.h`, especially `get_negative_block` and `is_lowest_block`.

## Risks

The primary risk is silent numeric corruption. A changed literal, missing row, extra row, or reordered row would still compile if the table remains syntactically valid, but long-double formatting would return incorrect decimal digits for the affected negative-exponent/block combinations.

Boundary risks are cross-chunk: this chunk begins at table index 50312, after the start of the `idx == 99` range at index 50097, and ends at index 52824 before the end of the `idx == 101` range at index 53135. Off-by-one changes in adjacent chunks would shift all later lookups.

The table is large and unannotated, so manual review cannot derive the constants locally. Regeneration or comparison against an authoritative generator/test oracle is needed to prove literal correctness.

## Unresolved Cross-Chunk References

- The declaration of `POW10_SPLIT_2` and earlier rows are outside this chunk.
- The start of logical group `idx == 99` is outside this chunk.
- The end of logical group `idx == 101` is outside this chunk.
- The closing brace of `POW10_SPLIT_2` and the header guard close are outside this chunk.
- The generation method for these constants is not visible in this slice.


### chunk_e2be7f96ffc2_0036 lines 88786-91309

# Chunk Research: chunk_e2be7f96ffc2_0036

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`  
Line range: 88786-91309

## Scope

This chunk is a data-only slice of LLVM libc's generated-looking Ryu long-double constants header. It sits inside the declaration:

`constexpr uint64_t POW10_SPLIT_2[][5] = { ... };`

The requested lines contain 2,524 table rows. Each row is a five-limb `uint64_t` initializer used as a precomputed multiword power-of-10 related value for long-double decimal conversion. There are no functions, classes, templates, conditionals, loops, macros, namespace declarations, or include directives in this range.

The chunk starts at `POW10_SPLIT_2` zero-based entry 52825 and ends at entry 55348. It is not aligned to the beginning or end of the table, so both neighboring chunks are required for a complete table view.

## APIs And Data Defined

- The visible API surface is a contiguous part of the `POW10_SPLIT_2` constant array.
- Each visible element has exactly five unsigned integer literals, matching the array type `uint64_t[][5]`.
- The values are anonymous table entries; no per-row names, comments, semantic tags, or generated indexes are present in this slice.
- The table is declared `constexpr`, so callers can use it in constant-evaluation-capable code paths and compilers can place it in read-only storage.
- The rows are consumed indirectly by index arithmetic against `POW10_OFFSET_2` and `MIN_BLOCK_2`; this chunk alone does not define which decimal exponent/block each row represents.

The file-level constants visible outside this chunk establish the shape of the data:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `MID_INT_SIZE = 320`
- `POW10_OFFSET_2[130]`
- `MIN_BLOCK_2[130]`
- `POW10_SPLIT_2[][5]`

For this chunk's row indexes, `POW10_OFFSET_2` sections overlap as follows:

- `idx 101`: offset range 52113-53135, visible overlap 52825-53135.
- `idx 102`: offset range 53136-54168, fully visible.
- `idx 103`: offset range 54169-55211, fully visible.
- `idx 104`: offset range 55212-56264, visible overlap 55212-55348.

## Control Flow

There is no local runtime control flow. The effective consumer flow is table-driven and occurs in `sources/llvm-project/libc/src/__support/float_to_string.h` when table mode is enabled:

1. `FloatToString<T>::get_negative_block` handles negative binary exponents for floating-point values.
2. It computes `idx = -exponent / IDX_SIZE`, where `IDX_SIZE` is 128.
3. It returns zero early when the requested decimal block is below `MIN_BLOCK_2[idx]`.
4. It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
5. It returns zero if `p >= POW10_OFFSET_2[idx + 1]`.
6. Otherwise it loads `val = POW10_SPLIT_2[p]`.
7. It combines the table value with the mantissa using `internal::mul_shift_mod_1e9`.

`FloatToString<T>::is_lowest_block` uses the same `POW10_OFFSET_2`/`MIN_BLOCK_2` indexing pattern to decide whether all lower decimal blocks are zero. This chunk therefore participates in both digit extraction and block-boundary decisions for negative-exponent long-double formatting.

## State Model

- The chunk defines immutable compile-time state, not mutable program state.
- The data represents precomputed 320-bit values split across five 64-bit limbs, matching `MID_INT_SIZE = 256 + 64`.
- The table entries are addressed by a derived flat index `p`; the logical grouping comes from `POW10_OFFSET_2`, not from syntax in this chunk.
- The row order is semantically significant. Inserting, deleting, or reordering a single row shifts every subsequent flat index and breaks offset-table lookup.
- Numeric fidelity is the central invariant: every limb value is part of a precomputed arithmetic constant used to produce decimal digit blocks.

## Dependencies

- `hdr/stdint_proxy.h` supplies the fixed-width integer types used by the table declaration.
- `<stddef.h>` supplies `size_t` for file-level size constants.
- `float_to_string.h` includes this header when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` is defined.
- Table-mode long-double conversion depends on `POW10_OFFSET_2`, `MIN_BLOCK_2`, `TABLE_SHIFT_CONST`, `IDX_SIZE`, `UInt<MID_INT_SIZE>`, and `internal::mul_shift_mod_1e9`.
- Runtime printf-style formatting paths reach this data through `FloatToString<T>` and the libc printf floating decimal converter stack.
- Alternative calculation modes guarded by `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`, or no-table options can bypass direct use of this table.

## Risks

- A single incorrect literal can create wrong decimal digits for a narrow range of long-double values and may be difficult to catch without exhaustive or targeted conversion tests.
- Boundary errors are high risk because this chunk begins and ends in the middle of `POW10_SPLIT_2`; row count and order must remain synchronized with adjacent chunks.
- Offset-table consistency is critical. The visible rows overlap `POW10_OFFSET_2` groups 101 through 104, so any mismatch between these row positions and `POW10_OFFSET_2` will cause wrong table values or premature zero-block decisions.
- The array has an inferred first dimension. The compiler checks that each row has five elements, but it does not check that the total row count matches the last offset value or the generator's intended table size.
- The values use `u` suffixes with literals that can exceed 32 bits. In C++ this is still valid when the value fits an unsigned integer type, but generated literals must remain within `uint64_t`.
- Manual edits are especially brittle because the table has no inline comments, checksums, or row indexes to expose accidental row movement.
- Because this data is selected by long-double configuration, platform differences such as x86 80-bit versus IEEE binary128 long double affect which tests exercise the table.

## Unresolved Cross-Chunk References

- Previous chunks contain the declaration of `POW10_SPLIT_2`, its first 52825 rows, and the start of `idx 101`'s offset range. They are required to verify the flat index leading into line 88786.
- The current chunk starts partway through the `POW10_OFFSET_2[101]` range; entries 52113-52824 are outside this report.
- The current chunk ends partway through the `POW10_OFFSET_2[104]` range; entries 55349-56264 are outside this report.
- Later chunks contain the rest of `POW10_SPLIT_2`, the closing brace of the array, and the header guard close at the end of the file.
- The generator or source-of-truth for these constants is not visible in this chunk. Final per-file research should identify how the constants are produced and whether any validation tests compare table-mode formatting against calculation-mode formatting.


### chunk_3a7bba7970c7_0037 lines 91310-93821

# Chunk Research: chunk_3a7bba7970c7_0037

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`  
Line range: 91310-93821

## Scope

This chunk is a data-only middle slice of LLVM libc's generated long-double Ryu constants header. The requested range lies entirely inside the already-open `constexpr uint64_t POW10_SPLIT_2[][5]` initializer, which starts at line 35960.

The chunk contains 2,512 consecutive five-limb table rows and no declarations, functions, classes, templates, macros, branches, loops, comments, or namespace transitions. Counting the first `POW10_SPLIT_2` initializer at line 35961 as row 0, this range covers rows 55349 through 57860.

## APIs And Data Defined

- This chunk does not introduce a new API symbol. It contributes rows to the file-scope `POW10_SPLIT_2` constant array.
- Each entry has the fixed shape `uint64_t[5]`, matching the file-level `MID_INT_SIZE = 320`.
- Values are decimal unsigned integer literals with `u` suffixes. The first four limbs often use full 64-bit ranges; the fifth limb is usually a smaller high limb but remains part of the fixed-width representation.
- The rows are addressed positionally by `float_to_string.h`; individual entries have no names or local metadata.
- From `POW10_OFFSET_2`, this slice covers the tail of bucket 104 (`55212..56264`), all of bucket 105 (`56265..57327`), and the start of bucket 106 (`57328..58399`). The corresponding `MIN_BLOCK_2` values are 441, 445, and 450.

## Control Flow

There is no executable control flow in this chunk. Runtime control is external in `sources/llvm-project/libc/src/__support/float_to_string.h`:

1. The negative-exponent table path computes `idx = -exponent / IDX_SIZE`.
2. It returns zero when `block_index < MIN_BLOCK_2[idx]`.
3. It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
4. It bounds-checks `p` against `POW10_OFFSET_2[idx + 1]`.
5. It reads `POW10_SPLIT_2[p]` and passes that five-limb value into `internal::mul_shift_mod_1e9(...)` with `TABLE_SHIFT_CONST`.

This chunk affects only conversions whose computed `p` falls in rows 55349-57860.

## State And Data Effects

- The chunk stores immutable compile-time data only.
- It performs no reads, writes, allocation, locking, I/O, or runtime initialization.
- Row order is semantic state: `POW10_OFFSET_2` and `MIN_BLOCK_2` map exponent/block pairs to absolute row positions, so the same literal values at different positions would mean different conversion inputs.
- The visible data includes normal dense five-limb rows, sparse rows with leading zero limbs near bucket transitions, and small seed-like rows with trailing zero limbs. These sparse rows are expected in generated fixed-width big-integer tables and should not be normalized or removed locally.

## Dependencies

- `hdr/stdint_proxy.h` supplies `uint64_t`, `uint32_t`, and `uint16_t`.
- `<stddef.h>` supplies `size_t`.
- File-level constants outside this chunk define the table contract: `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, `POW10_OFFSET_2`, and `MIN_BLOCK_2`.
- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header and reads `POW10_SPLIT_2` in table mode for negative long-double decimal block extraction, lowest-block detection, and zero-block calculations.
- `sources/llvm-project/libc/utils/mathtools/ryu_tablegen.py` contains generator logic for the split power tables and matching offset/min-block arrays. This chunk should be treated as generated output.

## Risks And Invariants

- Numeric fidelity is the main invariant. A single wrong limb can compile cleanly but produce incorrect long-double decimal digits for a narrow exponent/block combination.
- Positional integrity is equally important. Inserting, deleting, or reordering any row would shift later `p` lookups and desynchronize this table from `POW10_OFFSET_2`.
- The five-limb width must remain synchronized with `MID_INT_SIZE = 320` and the consumer's `UInt<MID_INT_SIZE>` operations.
- Boundary validation is incomplete from this slice alone because it starts and ends mid-initializer and mid-offset-bucket.
- Manual review cannot prove mathematical correctness of these generated constants. Practical validation requires regeneration from the table generator or conversion tests that exercise table-mode long-double formatting.
- The table is header-resident `constexpr` data; changes can affect compile-time and object data for translation units that instantiate the table-backed path.

## Unresolved Cross-Chunk References

- The declaration of `POW10_SPLIT_2`, file includes, include guard, sizing constants, and offset/min-block arrays are before this chunk.
- Rows before 55349 complete the earlier portion of bucket 104 and all preceding negative-exponent buckets.
- Rows after 57860 continue bucket 106 and the remainder of `POW10_SPLIT_2` through its final row and closing brace.
- The exact mathematical exponent/block meaning of each row requires the generator and the full offset/min-block tables, not just this slice.
- Runtime rounding, digit emission, and formatting policy are implemented in `float_to_string.h` and downstream conversion code outside this constants chunk.


### chunk_a60ec6554864_0038 lines 93822-96332

# Chunk Research: chunk_a60ec6554864_0038

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 93822-96332

## Scope

This chunk is a contiguous data-only slice of the generated long-double Ryu constants header. It is inside the `constexpr uint64_t POW10_SPLIT_2[][5]` table, which begins at line 35960. The requested range contains 2,511 table rows and no declarations, functions, macros, preprocessor branches, namespace boundaries, comments, or closing braces.

The rows in this range are five-limb `uint64_t` initializer records. Each source line is one record shaped as `{ limb0, limb1, limb2, limb3, limb4 }`, using unsigned integer literals with `u` suffixes. The first visible row is line 93822:

```cpp
{12713544308133482338u, 14826540763707155708u, 15030209233828778494u, 11862140880931262218u, 575477u},
```

The last visible row is line 96332:

```cpp
{13348236617965598406u, 18274126267595814730u, 7456732600948377130u, 17726416003712489476u, 3599441u},
```

## APIs And Data Defined

- This chunk contributes entries to `POW10_SPLIT_2`, a header-level `constexpr uint64_t` lookup table with five 64-bit limbs per entry.
- It does not define a new API by itself; its API surface is positional. Consumers index `POW10_SPLIT_2[p]`, so each row's meaning is determined by its absolute table index and by `POW10_OFFSET_2`/`MIN_BLOCK_2`.
- Within `POW10_SPLIT_2`, this line range covers zero-based table indices `57861..60371` inclusive.
- The range starts in the group whose offset metadata is `POW10_OFFSET_2[106] = 57328` and `MIN_BLOCK_2[106] = 450`; for that group, this chunk covers `p = 57861..58399`, corresponding to decimal block indices `983..1521`.
- It fully covers group `107`, where `POW10_OFFSET_2[107] = 58400` and `MIN_BLOCK_2[107] = 454`; for that group, this chunk covers `p = 58400..59481`, corresponding to decimal block indices `454..1535`.
- It partially covers group `108`, where `POW10_OFFSET_2[108] = 59482` and `MIN_BLOCK_2[108] = 458`; for that group, this chunk covers `p = 59482..60371`, corresponding to decimal block indices `458..1347`.

## Control Flow

There is no runtime control flow in this chunk. It is compile-time constant data.

The relevant consuming flow is in `sources/llvm-project/libc/src/__support/float_to_string.h` table mode:

1. Conversion code derives `idx` from a negative binary exponent using `IDX_SIZE`.
2. It returns zero for blocks before `MIN_BLOCK_2[idx]`.
3. It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
4. It returns zero if `p >= POW10_OFFSET_2[idx + 1]`.
5. Otherwise it loads `val = POW10_SPLIT_2[p]` and uses that multi-limb value in later multiply/shift decimal-block extraction.

This chunk affects that flow only when the computed `p` lands in `57861..60371`.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes.
- Its constants become part of the program image for long-double float-to-decimal conversion when the mega long double table is used.
- The table rows represent precomputed multi-limb chunks used to avoid recalculating large powers during conversion.
- Because the array type is `uint64_t[][5]`, every row must remain exactly five elements wide. A row with too few or too many limbs would either fail compilation or corrupt positional interpretation depending on the edit.
- Numeric values are expected to fit within `uint64_t`. The fifth limb is often much smaller than 64 bits in this range, but it is still stored as a `uint64_t` element.

## Dependencies

- The table declaration and constants above this chunk come from the same header:
  - `TABLE_SHIFT_CONST = 120`
  - `IDX_SIZE = 128`
  - `MID_INT_SIZE = 256 + 64`
  - `POW10_OFFSET_2[130]`
  - `MIN_BLOCK_2[130]`
- `float_to_string.h` is the visible consumer of `POW10_SPLIT_2`, `POW10_OFFSET_2`, `MIN_BLOCK_2`, `IDX_SIZE`, and `TABLE_SHIFT_CONST`.
- The active code path depends on build-time configuration. In table mode, `POW10_SPLIT_2[p]` is read directly. Other configurations can use calculation helpers instead of this table.
- The correctness of this chunk depends on the generator or source data that produced the full Ryu long-double table; that generator is not visible in this chunk.

## Risks And Invariants

- The primary invariant is positional integrity. Reordering, deleting, inserting, or changing one row shifts or corrupts every later `p` lookup.
- Chunk boundaries split logical metadata groups. This range starts after group 106 began and ends before group 108 finishes, so this chunk is not independently meaningful without earlier and later rows.
- `POW10_OFFSET_2` and `MIN_BLOCK_2` must stay synchronized with table length and row ordering. A numeric table edit can compile while producing incorrect decimal output.
- Values are dense generated constants with no local semantic labels. Manual review cannot infer a row's correctness from neighboring rows except for shape and range checks.
- The fifth limb's smaller-looking values are not padding. Treating them as comments, flags, or optional data would break the five-limb integer representation.
- Since this is in a widely included header, edits can increase compile time, object size, or binary data size if the table is duplicated by linkage or configuration choices.

## Unresolved Cross-Chunk References

- Lines before 93822 contain the declaration of `POW10_SPLIT_2` and all table rows for indices `0..57860`.
- Lines after 96332 contain the rest of group 108, subsequent groups through `POW10_OFFSET_2[129]`, and the closing `};`/include guard.
- The exact mathematical generation formula for each five-limb row is outside this chunk.
- The full long-double conversion behavior is determined by `float_to_string.h`, floating-point format traits, and build flags such as table-vs-calculation mode, none of which are defined in this chunk.


### chunk_5b0efb9fe7b1_0039 lines 96333-98854

# Chunk Research: chunk_5b0efb9fe7b1_0039

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 96333-98854

## Scope

This chunk is a contiguous segment of the `constexpr uint64_t POW10_SPLIT_2[][5]` initializer in `ryu_long_double_constants.h`. The table declaration begins earlier at line 35960, and this chunk contains 2,522 five-limb unsigned integer rows. It does not introduce functions, classes, macros, namespaces, branches, or comments; every line is table data.

Within `POW10_SPLIT_2`, the first row of this chunk corresponds to table index `p = 96333 - 35961 = 60372`, and the last row corresponds to `p = 98854 - 35961 = 62893`, because the first table entry is on line 35961. Using `POW10_OFFSET_2`, this range covers:

- Tail of `idx=108`: `p=60372..60574`, relative entries `890..1092`, decimal block indexes `1348..1550`.
- Full `idx=109`: `p=60575..61677`, decimal block indexes `462..1564`.
- Full `idx=110`: `p=61678..62789`, decimal block indexes `467..1578`.
- Start of `idx=111`: `p=62790..62893`, decimal block indexes `471..574`.

## APIs And Data Shape

The visible API surface is the global header-level constant `POW10_SPLIT_2`, declared as `constexpr uint64_t[][5]`. Each row is a five-word little multi-precision value consumed as a `UInt<MID_INT_SIZE>` value, where this long-double constants header sets `MID_INT_SIZE` to `256 + 64`. The rows are unsigned integer literals with a `u` suffix and are therefore compile-time data only.

This chunk depends on the table layout established outside the line range:

- `TABLE_SHIFT_CONST = 120` defines the shift used with table-mode multiplication.
- `IDX_SIZE = 128` groups binary exponents into offset buckets.
- `POW10_OFFSET_2[130]` maps each negative-exponent bucket to a start index in `POW10_SPLIT_2`.
- `MIN_BLOCK_2[130]` maps the same bucket to the first non-zero decimal block stored in the table.

No direct API is callable from this chunk. The table is indirectly used by `sources/llvm-project/libc/src/__support/float_to_string.h` in table mode.

## Control Flow

There is no local control flow in this chunk. Runtime flow occurs in `FloatToString::get_negative_block` in `float_to_string.h`: for a negative binary exponent, it computes `idx = -exponent / IDX_SIZE`, returns zero for blocks before `MIN_BLOCK_2[idx]`, computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`, returns zero if `p >= POW10_OFFSET_2[idx + 1]`, and otherwise loads `val = POW10_SPLIT_2[p]`.

The loaded row is passed to `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)` with `shift_amount = TABLE_SHIFT_CONST + (-exponent - pos_exp)`, where `pos_exp = idx * IDX_SIZE`. As a result, each row in this chunk supplies one cached power/scaling value for extracting a 9-digit decimal block from a long-double mantissa.

`float_to_string.h` also uses the same offset table in `is_lowest_block`, where `p >= POW10_OFFSET_2[idx + 1]` determines whether all remaining digits after the requested negative block are zero. `zero_blocks_after_point` uses `MIN_BLOCK_2` for the number of leading zero blocks after the decimal point.

## State And Invariants

The state represented here is immutable compile-time numeric data. Correctness depends on positional invariants rather than local names:

- Every row must contain exactly five `uint64_t`-compatible limbs.
- The row order must match `POW10_OFFSET_2` and `MIN_BLOCK_2`; consumers perform raw index arithmetic and do not validate row contents.
- Rows with leading zero limbs are meaningful and occur throughout the chunk. This slice includes multiple low-significance-zero regions, such as the run beginning around line 96514 and ending before line 96536, followed immediately by small low-limb rows. These are data transitions, not padding.
- The final limb is often much smaller than 64 bits, but still occupies a full `uint64_t` slot because the table is fixed-width.

## Dependencies

Header dependencies visible for the whole file are `hdr/stdint_proxy.h` for fixed-width integer types and `<stddef.h>` for `size_t`. Runtime consumers depend on `UInt`, `mul_shift_mod_1e9`, exponent grouping helpers, and compile-time configuration in `float_to_string.h`.

This chunk is active only for the default table-backed conversion path. If `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`, or `LIBC_COPT_FLOAT_TO_STR_NO_TABLE` selects a calculation path, `POW10_SPLIT_2` is bypassed for the corresponding operations.

## Risks

The main risk is silent numeric corruption. A single changed literal, reordered row, missing row, or added row would compile successfully but shift every subsequent `p` lookup and produce incorrect decimal digits for affected long-double values.

Boundary risk is cross-chunk. This chunk starts and ends mid-table, not at a declaration or bucket boundary. Its first rows continue `idx=108` data from the previous chunk, and its final rows are only the beginning of `idx=111`; validation requires neighboring chunks and the full `POW10_OFFSET_2`/`MIN_BLOCK_2` arrays.

There is also size and portability risk. The file is extremely large, and every row is included through a header `constexpr` initializer. Tooling that rewrites or formats this file could accidentally normalize suffixes, wrap rows, or disturb initializer commas. The values rely on `uint64_t` width and on the consumer interpreting the five limbs consistently.

## Unresolved Cross-Chunk References

- The table declaration, opening brace, and prior `POW10_SPLIT_2` entries are outside this chunk.
- The remainder of `idx=111` and all later table entries are outside this chunk.
- The closing brace and include guard are outside this chunk.
- The generator or provenance for these constants is not visible here; verifying the numeric values requires external generation logic or comparison against upstream LLVM libc data.
- The inclusion decision between this long-double constants header and the smaller `ryu_constants.h` is controlled outside this chunk.


### chunk_2c11cb68082c_0040 lines 98855-101366

# Chunk Research: chunk_2c11cb68082c_0040

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 98855-101366

## Scope

This chunk is a data-only slice inside LLVM libc's long-double Ryu constants header. It contains 2,512 initializer rows from the middle of:

```c++
constexpr uint64_t POW10_SPLIT_2[][5] = {
```

The table declaration starts at line 35960 and the first row starts at line 35961, so this line range corresponds to `POW10_SPLIT_2` table indices 62894-65405. Every visible line is a five-limb unsigned integer initializer:

```c++
{ limb0u, limb1u, limb2u, limb3u, limb4u },
```

The range starts in the middle of exponent bucket `idx == 111`, includes all of `idx == 112`, and ends in the middle of `idx == 113`:

- `idx == 111`: table range 62790-63911, chunk-visible subrange 62894-63911, exponent bucket `-14208`
- `idx == 112`: table range 63912-65044, fully visible, exponent bucket `-14336`
- `idx == 113`: table range 65045-66187, chunk-visible subrange 65045-65405, exponent bucket `-14464`

No declarations, functions, macros, namespaces, comments, or table delimiters begin or end in the requested lines.

## APIs And Data Defined

- This chunk contributes rows to the header-level `constexpr uint64_t POW10_SPLIT_2[][5]` table.
- It does not define an independently named API. Consumers reach these constants only by computed numeric index.
- Each row has exactly five unsigned integer literals compatible with `uint64_t`.
- The first four limbs are 64-bit chunks of a generated fixed-width integer; the fifth limb is commonly much smaller and represents the high residual limb.
- The rows are consumed as values assignable into `UInt<MID_INT_SIZE>`, where `MID_INT_SIZE` is defined earlier in this header as `(256 + 64)`.

The semantic meaning of each row is provided by companion arrays outside this chunk:

```c++
p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]
val = POW10_SPLIT_2[p]
```

For the bucket portions visible here, `MIN_BLOCK_2[111..113]` is `471, 475, 479`, and `POW10_OFFSET_2[111..114]` is `62790, 63912, 65045, 66188`.

## Control Flow

There is no local runtime control flow in this chunk. It is a contiguous initializer-list segment.

The relevant consuming control flow is in `sources/llvm-project/libc/src/__support/float_to_string.h`, in the table-mode negative-exponent path for floating-point-to-decimal conversion:

1. `FloatToString<T>::get_negative_block` runs when the adjusted binary exponent is negative.
2. It computes `idx = -exponent / IDX_SIZE`, with `IDX_SIZE == 128`.
3. It returns zero if `block_index < MIN_BLOCK_2[idx]`.
4. It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
5. It returns zero if `p >= POW10_OFFSET_2[idx + 1]`.
6. It loads `val = POW10_SPLIT_2[p]`.
7. It calls `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)` using `TABLE_SHIFT_CONST == 120` to extract a nine-digit decimal block.

Rows in this chunk are reachable only when the computed `p` lands in 62894-65405. That corresponds to negative long-double exponent buckets 111-113 and only the block-index subranges selected by `MIN_BLOCK_2` and `POW10_OFFSET_2`.

## State And Data Effects

- The chunk is immutable compile-time data.
- It performs no I/O, allocation, branching, arithmetic, or mutation by itself.
- It contributes to binary size and compile-time parsing cost through the large `constexpr` table.
- The data affects emitted decimal digit blocks for long-double formatting in table mode. A single incorrect limb can produce wrong decimal output for a narrow exponent/block region.
- Row order is part of the state contract. Consumers do not identify rows by name, so insertion, deletion, or reordering would shift later flat indices and desynchronize the table from `POW10_OFFSET_2`.
- Leading zero limbs are valid where they occur. They represent low zero limbs in the generated multi-precision value, not absent data.

## Dependencies

- Depends on `hdr/stdint_proxy.h` for fixed-width integer types and `<stddef.h>` for `size_t`, both included near the top of the header.
- Depends on earlier constants in the same header: `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, `POW10_OFFSET_2`, and `MIN_BLOCK_2`.
- Consumed by `sources/llvm-project/libc/src/__support/float_to_string.h` through `POW10_SPLIT_2[p]`.
- Runtime arithmetic consumers include `UInt<MID_INT_SIZE>` and `internal::mul_shift_mod_1e9`.
- The surrounding file also contains `POW10_SPLIT`, the positive-exponent companion table, and a smaller non-long-double analogue exists in `sources/llvm-project/libc/src/__support/ryu_constants.h`.
- Build configuration can bypass this table through calculation modes such as dyadic-float or integer-calculation paths; direct lookup is relevant to the table-backed long-double path.

## Risks And Invariants

- Row shape is an invariant: every initializer must contain exactly five unsigned integer constants.
- Index continuity is critical. The first visible row is `POW10_SPLIT_2[62894]`, not a standalone subtable entry.
- The chunk boundaries cut through generated groups. The start of `idx == 111` is before this chunk, and the end of `idx == 113` is after it.
- `POW10_OFFSET_2` must remain monotonic and aligned with physical row order. For this chunk, offsets `62790`, `63912`, `65045`, and `66188` bracket the visible buckets.
- `MIN_BLOCK_2` must stay aligned with the same `idx` values. If entries `471`, `475`, or `479` change without regenerating the table, `block_index` maps to the wrong split constant.
- The fifth limb is often small, but it is still semantically part of the 320-bit representation. Narrowing the row type or dropping high limbs would corrupt conversion.
- Manual edits are high risk because the values have no local arithmetic pattern that can be audited by inspection.
- Syntax-only build coverage would not prove numeric correctness. Useful validation needs long-double formatting tests that exercise negative exponent buckets 111-113 and block indices mapping into 62894-65405.

## Unresolved Cross-Chunk References

- The header guard, includes, table metadata, and `POW10_SPLIT_2` declaration are before line 98855.
- Rows for `POW10_SPLIT_2` indices 62790-62893, the beginning of `idx == 111`, are immediately before this chunk.
- Rows for `POW10_SPLIT_2` indices 65406-66187, the remainder of `idx == 113`, are immediately after this chunk.
- Later `idx` groups and the closing brace of `POW10_SPLIT_2` are outside this chunk.
- The generator or proof source for these numeric constants is not visible in the requested lines.
- This report cannot independently validate the 2,512 numeric constants; correctness depends on the external table-generation process and cross-checking against long-double conversion tests.


### chunk_aac8cc276227_0041 lines 101367-103877

# Chunk Research: chunk_aac8cc276227_0041

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 101367-103877

## Scope

This chunk is a contiguous interior slice of the `constexpr uint64_t POW10_SPLIT_2[][5]` initializer in `ryu_long_double_constants.h`. It contains 2,511 table rows. Counting from the start of `POW10_SPLIT_2` at line 35960, these rows correspond to 0-based table entries `65406..67916`.

The first row in this chunk is:

```cpp
{5828194946883323773u, 1841725562661628116u, 2713418418050213584u, 5921908678356033868u, 1470269u},
```

The last row in this chunk is:

```cpp
{11177257373022239178u, 8845752170773120002u, 14257796035864337628u, 3562241969200875662u, 3250405u},
```

## APIs And Data Shape

The chunk does not define functions, classes, macros, or named APIs by itself. Its public surface is participation in the file-scope `constexpr uint64_t POW10_SPLIT_2[][5]` array.

Each entry is five unsigned 64-bit limbs used to materialize a fixed-width `UInt<MID_INT_SIZE>` value, with `MID_INT_SIZE == 320` for this long-double specialization. The table is selected by `float_to_string.h` table mode for negative binary exponents. The relevant lookup is:

```cpp
const uint32_t p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx];
val = POW10_SPLIT_2[p];
```

Because `POW10_SPLIT_2` is declared with an inferred first dimension, this chunk's correctness depends on row order and total row count rather than local symbolic labels.

## Control Flow

There is no local control flow inside this chunk. Control enters indirectly through `FloatToString<...>::get_negative_block` in `sources/llvm-project/libc/src/__support/float_to_string.h`.

The consumer flow is:

1. Use `idx = -exponent / IDX_SIZE`, where `IDX_SIZE == 128`.
2. Return zero if `block_index < MIN_BLOCK_2[idx]`.
3. Compute `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
4. Return zero if `p >= POW10_OFFSET_2[idx + 1]`.
5. Load `POW10_SPLIT_2[p]` and pass it to `internal::mul_shift_mod_1e9`.

This chunk's `POW10_SPLIT_2` entries are therefore reached only in table mode, only for negative exponents, and only after the `MIN_BLOCK_2` lower-bound and `POW10_OFFSET_2[idx + 1]` upper-bound checks accept the requested decimal block.

## State And Index Coverage

This chunk is immutable compile-time state. It does not mutate any process state and has no initialization side effects beyond static constant data emission.

The covered `POW10_SPLIT_2` indexes overlap these `POW10_OFFSET_2` regions:

| `idx` | table range | coverage in this chunk | `MIN_BLOCK_2[idx]` |
|---:|---:|---:|---:|
| 113 | `65045..66187` | tail `65406..66187` | 479 |
| 114 | `66188..67339` | full region | 484 |
| 115 | `67340..68501` | full region | 488 |
| 116 | `68502..69673` | prefix `68502..67916` | 492 |

For accepted lookups in these regions, the external decimal `block_index` maps to a table offset as `block_index = p - POW10_OFFSET_2[idx] + MIN_BLOCK_2[idx]`. This means the chunk starts partway through the `idx == 113` block sequence and ends partway through the `idx == 116` sequence.

## Dependencies

Direct dependencies in this header:

- `hdr/stdint_proxy.h` for fixed-width integer aliases such as `uint64_t`, `uint32_t`, and `uint16_t`.
- `<stddef.h>` for `size_t`.
- `TABLE_SHIFT_CONST`, `IDX_SIZE`, and `MID_INT_SIZE` constants defined earlier in the same file.
- `POW10_OFFSET_2` and `MIN_BLOCK_2`, also defined earlier in the same file, to address `POW10_SPLIT_2`.

Consumer dependencies visible from `float_to_string.h`:

- `UInt<MID_INT_SIZE>` must accept five-limb rows from this table.
- `internal::mul_shift_mod_1e9` consumes the selected table value and the computed shift.
- Compile-time options decide whether this table is used. `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`, or no-table modes bypass this exact lookup.

## Risks

- Off-by-one or row-order corruption in this chunk would silently redirect many negative-exponent long-double digit blocks because rows are addressed by dense numeric offsets, not named entries.
- Boundary rows are cross-chunk sensitive. The first row is not the start of a `POW10_OFFSET_2` region, and the last row is not the end of one.
- The table relies on every row containing exactly five `uint64_t`-compatible literals. A missing literal, extra literal, missing comma, or accidental signed/non-unsigned suffix change would affect compile-time parsing or value materialization.
- Values in the fifth limb are often much smaller than 64 bits, but they are still significant high limbs. Treating them as padding would corrupt the reconstructed 320-bit constants.
- Because this table is generated numeric data, local review cannot prove mathematical correctness; verification must compare against the generator or against high-precision conversion tests.

## Unresolved Cross-Chunk References

- Rows before line 101367 complete the beginning of the `idx == 113` `POW10_OFFSET_2` region (`65045..65405`), so the start of this chunk cannot be validated as a region boundary in isolation.
- Rows after line 103877 complete the remainder of the `idx == 116` region (`67917..69673`), so the end of this chunk cannot be validated as a region boundary in isolation.
- The generation algorithm for `POW10_SPLIT_2` is not present in this chunk. Cross-file or upstream generator research is needed to prove that each five-limb row is the expected scaled power-of-ten reciprocal/power fragment.
- The exact call sites that instantiate the long-double specialization are outside this chunk. This report observes the table-mode consumer in `float_to_string.h`, but not all build configurations that select or bypass it.


### chunk_927150c601da_0042 lines 103878-106388

# Chunk Research: chunk_927150c601da_0042

Source: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 103878-106388

## Scope

This chunk is a contiguous data-only slice inside the generated `constexpr uint64_t POW10_SPLIT_2[][5]` table. The table starts at line 35960, so this line range corresponds to table entries approximately `POW10_SPLIT_2[67917]` through `POW10_SPLIT_2[70427]`.

Every line in the range is a five-limb unsigned integer initializer of the form:

```cpp
{ limb0u, limb1u, limb2u, limb3u, limb4u },
```

The values are 64-bit limbs except that the final limb is commonly much smaller, reflecting the high limb of a fixed-width multi-precision constant. There are no declarations, functions, macros, namespace transitions, comments, or closing delimiters in this chunk.

## APIs And Data Provided

The chunk contributes rows to `POW10_SPLIT_2`, one of the long-double Ryu conversion tables declared in this header. It is not an API by itself, but it is part of the header-level constant data consumed by `float_to_string.h`.

Relevant surrounding constants outside this chunk:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `MID_INT_SIZE = 256 + 64`
- `POW10_OFFSET_2[130]`
- `MIN_BLOCK_2[130]`
- `POW10_SPLIT_2[][5]`

Each row is loadable as a `UInt<MID_INT_SIZE>`-sized value through assignment from a five-element `uint64_t` initializer. The chunk therefore supplies precomputed large integer constants for table-mode negative-exponent decimal block extraction.

## Control Flow

There is no local control flow in this chunk. Its control-flow relevance is entirely through table lookup in `sources/llvm-project/libc/src/__support/float_to_string.h`.

The negative-exponent table-mode path computes:

```cpp
idx = -exponent / IDX_SIZE;
p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx];
val = POW10_SPLIT_2[p];
```

Before loading from `POW10_SPLIT_2`, the caller returns zero when `block_index < MIN_BLOCK_2[idx]` or when `p >= POW10_OFFSET_2[idx + 1]`. This chunk can be reached only when `p` falls in the covered entry interval. The loaded value is then used by `mul_shift_mod_1e9(mantissa, val, shift_amount)` to compute a decimal digit block.

Other helper paths use the same offset metadata to decide when remaining negative blocks are all zero and how many zero blocks appear after the decimal point.

## State And Invariants

The chunk is immutable `constexpr` state. Correctness depends on several cross-table invariants:

- `POW10_OFFSET_2` must map each exponent bucket to the correct contiguous subrange in `POW10_SPLIT_2`.
- `MIN_BLOCK_2` must match omitted leading zero blocks for the same exponent buckets.
- Each row must contain exactly five unsigned limbs, matching `MID_INT_SIZE = 320`.
- Row order is semantically significant; consumers index by computed offset rather than by named constants.
- The table must remain contiguous across chunk boundaries. There is no local marker that would allow this chunk to be reordered or independently validated.

The values in this range are heterogeneous high-precision constants; no monotonic or obvious per-line pattern is visible locally.

## Dependencies

Direct dependencies visible from the enclosing header:

- `hdr/stdint_proxy.h` for fixed-width integer types.
- `<stddef.h>` for `size_t`.

Runtime/compile-time consumers outside the chunk:

- `sources/llvm-project/libc/src/__support/float_to_string.h`, especially table-mode negative-exponent conversion for long double.
- `UInt<MID_INT_SIZE>` construction/assignment from the five-limb table row.
- `internal::mul_shift_mod_1e9`, which consumes the loaded multi-precision value.

Build configuration affects whether this table is used. Calculation modes guarded by options such as `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`, and no-table/specialized long-double modes may bypass or replace direct table lookup.

## Risks

- A single altered limb can silently corrupt decimal conversion for a narrow long-double exponent/block region.
- Insertions or deletions in this table shift all later indices and would desynchronize `POW10_OFFSET_2` from `POW10_SPLIT_2`.
- Because this chunk contains no local metadata, reviewers cannot verify the intended exponent buckets from the chunk alone.
- The large generated table is expensive to audit manually; validation should come from generator reproducibility and conversion tests covering long-double negative exponents.
- The header has very large compile-time data. Any accidental type widening, missing `u` suffix, or row-shape change could affect compile time, object size, or overload selection.

## Unresolved Cross-Chunk References

- The declaration and start of `POW10_SPLIT_2` are outside this chunk at line 35960.
- The table entries immediately before and after this range are outside the chunk and are required to preserve contiguous indexing.
- The meaning of covered indices `67917-70427` depends on `POW10_OFFSET_2` and `MIN_BLOCK_2`, both declared near the top of the file outside this chunk.
- The table terminator and any later declarations are outside this chunk.
- The generator or source-of-truth for these constants is not visible in this chunk.


### chunk_a462943eb33b_0043 lines 106389-108900

# Chunk Research: chunk_a462943eb33b_0043

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 106389-108900

## Scope

This chunk is a contiguous slice of the `constexpr uint64_t POW10_SPLIT_2[][5]` initializer that begins earlier at line 35960. The visible range contains 2,512 complete table rows, each with five unsigned integer limbs. No declarations, functions, preprocessor branches, namespaces, or closing delimiters occur inside this chunk.

## APIs and Data Exposed

The chunk contributes entries to the header-level `POW10_SPLIT_2` table. Because the table is declared as `constexpr` in a header, these rows become compile-time data available to every translation unit that includes the long-double Ryu constants header, directly or through `float_to_string.h`.

Each row has the shape:

```cpp
{ limb0, limb1, limb2, limb3, limb4 },
```

The limbs are `uint64_t` values, but the fifth limb in this chunk is often much smaller than 64 bits. The table width of five limbs matches `MID_INT_SIZE = 256 + 64`, meaning consumers can materialize each row into a 320-bit `UInt<MID_INT_SIZE>` value. The chunk does not name individual entries; index meaning is derived from the preceding `POW10_OFFSET_2` and `MIN_BLOCK_2` tables and from the position of these rows inside the full `POW10_SPLIT_2` array.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is external: consumers compute an index `p` and load `POW10_SPLIT_2[p]`.

In the visible consumer path in `sources/llvm-project/libc/src/__support/float_to_string.h`, negative-exponent table mode computes:

```cpp
p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx];
val = POW10_SPLIT_2[p];
```

The loaded row is then passed into `internal::mul_shift_mod_1e9(...)` to extract a base-1e9 decimal block for long-double formatting. Adjacent logic also uses `MIN_BLOCK_2` and `POW10_OFFSET_2[idx + 1]` to skip known-zero blocks and detect the lowest nonzero block. This chunk is therefore passive lookup data, but incorrect row order or row values would directly change decimal conversion output.

## State and Invariants

The chunk stores immutable compile-time state only. Important invariants visible or inferable from the chunk and surrounding declaration:

- Every initializer row must contain exactly five elements so it can initialize the five-limb table element type.
- Row order is semantically significant; no per-row keys exist.
- Values are unsigned integer literals with a `u` suffix and must remain within `uint64_t` range.
- The chunk starts and ends on complete rows, but neither boundary aligns to a table declaration or semantic exponent group visible in this chunk.
- All indexing safety depends on consistency across the full `POW10_SPLIT_2` row count and the offset metadata in `POW10_OFFSET_2` and `MIN_BLOCK_2`.

## Dependencies

Local declarations needed by this chunk's table:

- `hdr/stdint_proxy.h` supplies fixed-width integer types such as `uint64_t`, `uint32_t`, and `uint16_t`.
- `<stddef.h>` supplies `size_t` for related constants in the same header.
- `MID_INT_SIZE`, `IDX_SIZE`, `POW10_OFFSET_2`, and `MIN_BLOCK_2` define the table's representation and indexing contract outside this chunk.

Known consumer dependency:

- `sources/llvm-project/libc/src/__support/float_to_string.h` reads `POW10_SPLIT_2` in table mode for negative decimal block extraction, especially in `get_negative_block`, `is_lowest_block`, and `zero_blocks_after_point` support logic.

## Risks

- Generated-data fragility: this is a large generated constants table with no local assertions in the chunk. Single-value corruption can compile cleanly while causing rare long-double formatting mismatches.
- Index coupling: this slice has no local markers tying rows to exponents or blocks. Any insertion, deletion, or reordering would desynchronize offsets from table contents.
- Review difficulty: most rows have high-entropy numeric limbs, making manual validation impractical without regenerating constants or running exhaustive/targeted conversion tests.
- Header footprint: because this is `constexpr` data in a header, changes can affect compile time, object code generation, and every include-site that instantiates or references the table.
- Boundary opacity: chunk boundaries do not expose the preceding or following semantic group, so this report cannot confirm whether the first or last row corresponds to a specific `idx`/block range.

## Unresolved Cross-Chunk References

- The `POW10_SPLIT_2` declaration starts at line 35960 and continues far beyond this chunk; full table length and closing syntax are outside the requested range.
- `POW10_OFFSET_2` and `MIN_BLOCK_2`, declared near the top of the file, are required to map logical exponent/block requests to these row positions.
- The preceding chunk contains the rows immediately before line 106389 and is needed to verify continuity at the starting boundary.
- The following chunk contains rows after line 108900 and is needed to verify continuity at the ending boundary.
- Any generator script or upstream source of truth for these constants is not visible in this chunk; validating numeric correctness requires cross-file or external generation context.


### chunk_d6e805fef86f_0044 lines 108901-111412

# Chunk Research: chunk_d6e805fef86f_0044

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 108901-111412

## Scope

This chunk is a contiguous slice of the generated `POW10_SPLIT_2` lookup table used by LLVM libc's long-double Ryu/float-to-string support. It contains only table initializer rows, each shaped as five unsigned 64-bit integer literals:

```cpp
{word0u, word1u, word2u, word3u, word4u},
```

The requested range has 2,512 rows and no declarations, comments, functions, macros, conditionals, or closing braces. The rows are syntactically part of `constexpr uint64_t POW10_SPLIT_2[][5]`, whose declaration begins earlier in the same file at line 35960. Counting from the start of `POW10_SPLIT_2`, this chunk covers approximately zero-based rows 72941 through 75452.

## APIs And Data Defined

- No new API is introduced inside this line range; the API is the surrounding `constexpr` table symbol `POW10_SPLIT_2`.
- Each row contributes one 5-limb table entry to `POW10_SPLIT_2`. The element type is `uint64_t[5]`, but values are written with the `u` suffix and rely on contextual conversion to `uint64_t`.
- The first four limbs are mostly full-width 64-bit chunks. The fifth limb is a smaller high limb, generally in the low millions, representing the top bits of a wider precomputed integer.
- The chunk starts immediately after prior `POW10_SPLIT_2` data with:
  `{11910863576223847402u, 14743553843649626151u, 10683780180120190118u, 10264042383400687155u, 1138502u},`
- The chunk ends with:
  `{6255318253180128735u, 14152017936535487722u, 1269713439857116696u, 7381642614193274931u, 3598422u},`
- All 2,512 visible lines match the expected five-limb initializer format.

## Control Flow

There is no control flow in this chunk. Runtime behavior appears only in consumers that index the table.

In table mode, `sources/llvm-project/libc/src/__support/float_to_string.h` uses `POW10_SPLIT_2` for negative-exponent decimal block extraction. The visible consuming flow is:

1. Compute `idx = -exponent / IDX_SIZE` for a negative binary exponent.
2. Reject requested decimal blocks before `MIN_BLOCK_2[idx]`.
3. Compute `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
4. Treat `p >= POW10_OFFSET_2[idx + 1]` as a zero block.
5. Load `val = POW10_SPLIT_2[p]`.
6. Use `val` with `mul_shift_mod_1e9(mantissa, val, shift_amount)` to produce a 9-digit decimal block.

This chunk therefore participates in control flow indirectly: if a computed `p` lands in the row interval covered here, these constants determine the multiplication/shifting result and final decimal digits.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes by itself.
- It contributes compile-time storage for `POW10_SPLIT_2`, a large constant table embedded in the binary when long-double table mode is enabled.
- Consumer state affected by these rows includes decimal block values generated during long-double formatting for negative exponents.
- The table rows are position-sensitive. The numeric value of each row matters, but so does its exact ordinal position relative to `POW10_OFFSET_2` and `MIN_BLOCK_2`.
- Adjacent chunks before and after this range are part of the same aggregate initializer, so this chunk is not valid C++ as a standalone fragment.

## Dependencies

- Local header dependencies visible at the top of the file are `hdr/stdint_proxy.h` for fixed-width integer types and `<stddef.h>` for `size_t`.
- The declaration depends on earlier constants in the same file:
  - `TABLE_SHIFT_CONST = 120`
  - `IDX_SIZE = 128`
  - `POW10_OFFSET_2[130]`
  - `MIN_BLOCK_2[130]`
- Consumers in `float_to_string.h` depend on this table when neither dyadic-float calculation nor integer-calculation mode is selected for the relevant path.
- `POW10_SPLIT_2` is coupled to `POW10_OFFSET_2` and `MIN_BLOCK_2`; those arrays define which row range belongs to each coarse exponent bucket and which decimal blocks are implicitly zero.
- The arithmetic consumer also depends on `UInt<MID_INT_SIZE>`, `BlockInt`, `mul_shift_mod_1e9`, `FRACTION_LEN`, `BLOCK_SIZE`, and the long-double type configuration macros in `float_to_string.h`.

## Risks And Invariants

- The core invariant is exact generated-table fidelity. A single changed limb can produce incorrect decimal output for long-double values whose lookup index selects that row.
- Row order is as important as row content. Inserting, deleting, sorting, or deduplicating rows would desynchronize `POW10_OFFSET_2` indices and corrupt many later lookups.
- The chunk boundary is arbitrary and falls in the middle of the `POW10_SPLIT_2` initializer. Validators must not expect a declaration, opening brace, closing brace, or semicolon in this range.
- The table is large and repetitive, making manual review error-prone. Mechanical checks should verify row count, five-limb shape, and consistency with generated upstream data rather than only syntax.
- Although the fifth limb appears small in this chunk, it is still a `uint64_t` table element. Narrowing assumptions in external tooling would be unsafe.
- The constants are used for formatting precision-sensitive numeric output. Failures may appear only for specific long-double exponent/block combinations, so broad randomized or exhaustive conversion tests are better than spot checks.
- This header is likely generated; hand edits risk divergence from the generator and from the related offset/min-block metadata.

## Unresolved Cross-Chunk References

- The start of `POW10_SPLIT_2`, its declaration, and earlier rows are outside this chunk.
- Later `POW10_SPLIT_2` rows and the closing `};`/include guard are outside this chunk.
- The exact exponent buckets that map into this row interval require correlating `POW10_OFFSET_2` and `MIN_BLOCK_2` from earlier lines with consumer-provided `block_index` values.
- The build-time configuration deciding whether table mode is used is outside this chunk, primarily in `float_to_string.h` and libc compile options such as `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`, and `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE`.
- The generator or authoritative source for these constants is not present in this range, so the mathematical derivation of each row is external to the chunk.


### chunk_59d7a31fc249_0045 lines 111413-113924

# Chunk Research: chunk_59d7a31fc249_0045

Source: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 111413-113924

## Scope

This chunk is a contiguous data-only slice inside the generated `constexpr uint64_t POW10_SPLIT_2[][5]` table. The table starts at line 35960, so this line range corresponds to `POW10_SPLIT_2[75452]` through `POW10_SPLIT_2[77963]`.

Every line in the requested range is a five-limb unsigned integer initializer:

```cpp
{ limb0u, limb1u, limb2u, limb3u, limb4u },
```

There are no local declarations, functions, macros, comments, namespace boundaries, or table delimiters in this chunk. The chunk is therefore meaningful only as ordered table payload for the enclosing generated header.

## APIs And Data Provided

The chunk contributes precomputed long-double Ryu constants to `POW10_SPLIT_2`, the negative-exponent mega-table used when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` selects this header from `float_to_string.h`.

The relevant header-level constants are declared outside this range:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `MID_INT_SIZE = 256 + 64`
- `POW10_OFFSET_2[130]`
- `MIN_BLOCK_2[130]`
- `POW10_SPLIT_2[][5]`

The visible entries are five `uint64_t` limbs per row, matching the 320-bit `MID_INT_SIZE` shape. Using the surrounding offset metadata, this chunk covers:

- `idx = 121`, partial bucket: entries `75452-75683`, block indices `1504-1735`, `pos_exp = 15488`
- `idx = 122`, full bucket: entries `75684-76915`, block indices `518-1749`, `pos_exp = 15616`
- `idx = 123`, partial bucket: entries `76916-77963`, block indices `522-1569`, `pos_exp = 15744`

## Control Flow

There is no executable control flow in this chunk. Its values are reached by table-mode negative-exponent conversion in `sources/llvm-project/libc/src/__support/float_to_string.h`.

The consumer computes an exponent bucket and table position:

```cpp
idx = -exponent / IDX_SIZE;
p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx];
val = POW10_SPLIT_2[p];
```

The caller returns zero before the table load when `block_index < MIN_BLOCK_2[idx]` or when `p >= POW10_OFFSET_2[idx + 1]`. For positions in this chunk, the loaded `UInt<MID_INT_SIZE>` value is passed to `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)` to extract a 9-digit decimal block for a negative binary exponent.

Related helper paths use the same `POW10_OFFSET_2` and `MIN_BLOCK_2` metadata to determine whether a requested negative block is the lowest nonzero block and how many zero blocks follow the decimal point.

## State And Invariants

The chunk is immutable `constexpr` state. Correctness depends on these invariants:

- Row order is semantic; consumers address rows by numeric index, not by names.
- Each row must keep exactly five unsigned limbs so it remains compatible with `MID_INT_SIZE = 320`.
- `POW10_OFFSET_2` and `MIN_BLOCK_2` must remain synchronized with the omitted leading zero blocks and row counts for each negative-exponent bucket.
- The rows before line 111413 and after line 113924 must remain contiguous with this chunk. Any insertion, deletion, or reordering would shift later indices.
- The high limb is often much smaller than 64 bits, but it is still part of the fixed five-limb representation and must not be normalized away.

No local monotonic pattern or checksum is visible in the values, so the table cannot be audited reliably from this chunk alone.

## Dependencies

Direct enclosing-header dependencies:

- `hdr/stdint_proxy.h` for `uint32_t`, `uint16_t`, and `uint64_t`.
- `<stddef.h>` for `size_t`.

External generation and consumption dependencies:

- `sources/llvm-project/libc/utils/mathtools/ryu_tablegen.py` emits `POW10_SPLIT_2`, `POW10_OFFSET_2`, and `MIN_BLOCK_2` using `IDX_SIZE = 128` and `MID_INT_SIZE = 256 + 64`.
- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header only for the mega long-double table configuration.
- `UInt<MID_INT_SIZE>` and `internal::mul_shift_mod_1e9` consume the selected five-limb row during decimal block extraction.

Alternative conversion modes such as dyadic-float calculation, integer calculation, no-table mode, or disabled long-double specialization can bypass this table.

## Risks

- A single incorrect limb can silently produce wrong decimal digits for a narrow long-double exponent/block region.
- Adding or removing a row would desynchronize all subsequent `POW10_SPLIT_2` indices from `POW10_OFFSET_2`.
- Manual edits are high risk because this generated data has no local semantic labels, checksums, or bucket separators.
- Test coverage needs long-double negative-exponent cases that reach buckets `121-123`; generic positive-exponent or double-only tests may never touch this chunk.
- Object size and compile-time cost are sensitive to preserving the compact `uint64_t[5]` initializer shape.

## Unresolved Cross-Chunk References

- The declaration and start of `POW10_SPLIT_2` are outside this chunk at line 35960.
- The immediately preceding and following table entries are outside this chunk but are required for contiguous indexing.
- `POW10_OFFSET_2` and `MIN_BLOCK_2`, which define the bucket/block meaning of these rows, are declared near the top of the file outside this chunk.
- The end of `POW10_SPLIT_2` and the header guard terminator are outside this chunk.
- The consumer implementation in `float_to_string.h` and the generator in `ryu_tablegen.py` are outside this source chunk.


### chunk_90613c88442e_0046 lines 113925-116434

# Chunk Research: chunk_90613c88442e_0046

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 113925-116434

## Scope

This chunk is a slice of LLVM libc's generated long-double Ryu/printf constant header. It contains data rows only: 2,510 initializers for the `constexpr uint64_t POW10_SPLIT_2[][5]` table. There are no functions, types, branches, macros, namespace opens/closes, include directives, or comments inside the requested range.

Each visible row has five unsigned integer limbs. The first four entries are 64-bit limbs and the final entry is a smaller high limb used with `UInt<MID_INT_SIZE>`, where `MID_INT_SIZE` is declared earlier in the file as 320 bits. The file-level constants that give this table meaning are outside the chunk: `TABLE_SHIFT_CONST = 120`, `IDX_SIZE = 128`, `POW10_OFFSET_2[130]`, and `MIN_BLOCK_2[130]`.

The range begins and ends inside `POW10_SPLIT_2`. With the first data row of `POW10_SPLIT_2` at line 35961, this chunk covers table positions `p = 77964..80473`.

## APIs And Data Defined

The exported API surface is the compile-time table data itself:

- `POW10_SPLIT_2[p]` returns a five-limb unsigned integer constant used for negative decimal blocks in table mode.
- Rows are addressed indirectly through `POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`, not by source line.
- The source range contains no named declarations of its own; it extends a declaration that starts earlier at `constexpr uint64_t POW10_SPLIT_2[][5] = {`.

Visible rows map to these negative-exponent buckets:

- `idx = 123`: partial bucket tail. Visible table positions `77964..78157`, covering `block_index = 1570..1763` with `MIN_BLOCK_2[123] = 522`. Earlier rows for this bucket are in prior chunks.
- `idx = 124`: complete bucket. Visible table positions `78158..79408`, covering `block_index = 527..1777` with `MIN_BLOCK_2[124] = 527`.
- `idx = 125`: partial bucket head. Visible table positions `79409..80473`, covering `block_index = 531..1595` with `MIN_BLOCK_2[125] = 531`. Later rows for this bucket continue after the chunk.

The underlying mathematical role is to provide precomputed scaled constants for extracting 9-digit base-10 blocks after the decimal point from binary floating-point values. The paired offset and minimum-block tables compress away known-zero leading and trailing areas for each exponent bucket.

## Control Flow

There is no executable control flow in this chunk. Runtime or constexpr control flow exists in consumers, especially `sources/llvm-project/libc/src/__support/float_to_string.h`.

In the generic `FloatToString<T>::get_negative_block` table path, control flow around this table is:

1. Only negative binary exponents use the negative table; non-negative exponents return zero for negative blocks.
2. `idx = -exponent / IDX_SIZE` selects a coarse exponent bucket of 128 binary-exponent values.
3. Blocks before `MIN_BLOCK_2[idx]` return zero without reading `POW10_SPLIT_2`.
4. The table row index is computed as `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
5. If `p >= POW10_OFFSET_2[idx + 1]`, all lower blocks are known zero and the function returns zero.
6. Otherwise `val = POW10_SPLIT_2[p]` is multiplied by the explicit mantissa and shifted by `TABLE_SHIFT_CONST + (-exponent - idx * IDX_SIZE)`.
7. The resulting wide integer is reduced modulo `1e9` by `internal::mul_shift_mod_1e9` to produce one 9-digit decimal block.

This chunk therefore contributes only when a lookup lands in `p = 77964..80473`, which corresponds to negative-exponent buckets 123 through 125.

## State And Data Effects

The chunk has no mutable state, allocation, I/O, volatile access, or side effects. Its state contribution is immutable `constexpr` data compiled into the binary when `ryu_long_double_constants.h` is included.

The data participates in floating-point-to-decimal conversion state through these external values:

- the input floating-point mantissa and exponent extracted by `fputil::FPBits`;
- the requested decimal `block_index`;
- table metadata from `POW10_OFFSET_2` and `MIN_BLOCK_2`;
- the fixed scaling shift `TABLE_SHIFT_CONST`;
- `UInt<MID_INT_SIZE>` arithmetic in `float_to_string.h`.

Changing any row in this chunk changes decimal digits for the covered negative-exponent/block combinations. Because each returned block contains up to nine decimal digits, a single bad limb can produce localized formatting errors, rounding differences, or incorrect zero/non-zero decisions in downstream formatting code.

## Dependencies And Integration

- `hdr/stdint_proxy.h` and `<stddef.h>` provide integer and size types used by this header.
- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` is enabled.
- The generic table path in `FloatToString<T>` depends on `POW10_SPLIT_2`, `POW10_OFFSET_2`, `MIN_BLOCK_2`, `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, `BlockInt`, `EXP10_9`, and `internal::mul_shift_mod_1e9`.
- `sources/llvm-project/libc/src/__support/big_int.h` supplies the `UInt<N>` operations used to consume the five-limb constants.
- The long-double specialization in `float_to_string.h` normally uses a separate fixed-point algorithm unless `LIBC_COPT_FLOAT_TO_STR_NO_SPECIALIZE_LD` changes which implementation is active; with the mega-table path enabled, `MIN_BLOCK_2` is also used for long-double zero-block estimation.

## Risks And Invariants

- Numeric fidelity is the main invariant. The row values are generated constants; manual edits are hard to audit and may compile while silently corrupting formatted output.
- Row order is semantically significant. Offsets index by absolute row position, so inserting, deleting, or reordering rows would desynchronize `POW10_OFFSET_2` and every later bucket.
- The chunk starts mid-bucket and ends mid-bucket. Local completeness checks are not meaningful without adjacent chunks.
- Every row must retain exactly five unsigned integer initializers compatible with `uint64_t[5]`.
- The final limb is stored in a `uint64_t` slot even though visible values are much smaller. Treating it as a decimal block or count would be incorrect; it is a high limb of the scaled wide integer.
- `MIN_BLOCK_2` and `POW10_OFFSET_2` enforce bounds before table access. Any mismatch between these metadata arrays and this table can create wrong zero-block answers or out-of-range reads.
- The table is only one of several conversion strategies selected by compile-time flags. Tests that do not enable the mega-table or generic long-double path may not exercise these rows.

## Unresolved Cross-Chunk References

- The declaration start of `POW10_SPLIT_2`, its first 77,964 rows, and the start of bucket `idx = 123` are before this chunk.
- The remainder of bucket `idx = 125`, later buckets, the closing brace, and the include guard close are after this chunk.
- The generator or provenance for these constants is not visible in the requested range; validating the exact limbs requires the generation logic or an independent recomputation.
- The full behavior depends on `POW10_OFFSET_2`, `MIN_BLOCK_2`, `TABLE_SHIFT_CONST`, and consumer code in `float_to_string.h`, all outside the line range.
- Formatting-level effects depend on callers of `FloatToString`, printf/strfrom conversion code, rounding policy, and compile-time configuration flags outside this chunk.


### chunk_78af6a586067_0047 lines 116435-118947

# Chunk Research: chunk_78af6a586067_0047

Source: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 116435-118947

## Scope

This chunk is a contiguous slice of the `constexpr uint64_t POW10_SPLIT_2[][5]` initializer. The table declaration starts earlier in the same source file at line 35960 and ends later at line 120476, so this chunk contains data rows only. It does not introduce declarations, functions, types, macros, namespace changes, include directives, or closing delimiters.

The chunk covers 2,513 initializer rows. Because `POW10_SPLIT_2` row 0 appears on line 35961, this line range maps to table indices 80474 through 82986 inclusive.

## API Surface

Visible API contribution:

- Extends `POW10_SPLIT_2`, a header-level `constexpr uint64_t` two-dimensional array with five 64-bit limbs per row.
- Each row has the shape `{limb0, limb1, limb2, limb3, limb4}` and is consumed as a `UInt<MID_INT_SIZE>` value, where `MID_INT_SIZE` is `(256 + 64)`.
- The table participates in long-double decimal conversion table mode through `float_to_string.h`, specifically when table mode is enabled rather than `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`, or `LIBC_COPT_FLOAT_TO_STR_NO_TABLE`.

No callable API is defined in this chunk. Its behavior is entirely by positional lookup.

## Control Flow

There is no executable control flow in the chunk itself. Runtime/constexpr control flow reaches these rows from `FloatToString::get_negative_block` in `sources/llvm-project/libc/src/__support/float_to_string.h`:

- For a negative binary exponent, `idx = -exponent / IDX_SIZE`.
- `IDX_SIZE` is 128 for this long-double constants header.
- `block_index` values below `MIN_BLOCK_2[idx]` return zero before touching this table.
- The row offset is computed as `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
- If `p >= POW10_OFFSET_2[idx + 1]`, the requested block is past the table-backed nonzero range and returns zero.
- Otherwise `POW10_SPLIT_2[p]` is loaded and passed to `mul_shift_mod_1e9(mantissa, val, shift_amount)`.

For this chunk's table-index range:

- Indices 80474-80669 are the tail of `POW10_OFFSET_2` bucket `idx = 125`, whose range is 79409-80669.
- Indices 80670-81941 cover all of bucket `idx = 126`, whose range is 80670-81941.
- Indices 81942-82986 cover the start of bucket `idx = 127`, whose full range is 81942-83223 and continues after this chunk.

These buckets correspond to negative exponent groups selected by `-exponent / 128`, so they are reached for very small long-double values with negative binary exponents in the approximate ranges `-16000..-16127`, `-16128..-16255`, and `-16256..-16383`.

## State And Data

The chunk is immutable compile-time state. It contains precomputed split powers/reciprocals used to produce decimal digit blocks after the decimal point.

Important structural properties visible in this chunk:

- All rows contain exactly five unsigned integer literals with `u` suffixes.
- Most limbs use full-width 64-bit values; the fifth limb is often much smaller, matching a 320-bit table representation with high unused bits in the top limb.
- Some rows contain zero-valued leading limbs in nearby table regions, but this chunk is dominated by nonzero five-limb rows. Any zeros must be preserved because limb position is significant.
- The final row in this chunk is `{12861238105387496719u, 10477631071091732789u, 10057296196682930438u, 12001939743992619893u, 3679086u},` and bucket `idx = 127` continues in the next chunk.

## Dependencies

Direct dependencies visible from the surrounding file:

- `hdr/stdint_proxy.h` supplies fixed-width integer aliases such as `uint64_t`, `uint32_t`, and `uint16_t`.
- `<stddef.h>` supplies `size_t`.
- `TABLE_SHIFT_CONST = 120`, `IDX_SIZE = 128`, and `MID_INT_SIZE = 320` define the table interpretation used by consumers.
- `POW10_OFFSET_2[130]` provides bucket start offsets into `POW10_SPLIT_2`.
- `MIN_BLOCK_2[130]` maps negative exponent buckets to their first nonzero decimal block.

External consumer dependencies:

- `float_to_string.h` loads `POW10_SPLIT_2[p]` for negative exponent table-mode digit generation.
- `UInt<MID_INT_SIZE>` must accept construction/assignment from a five-limb `uint64_t` row.
- `mul_shift_mod_1e9` depends on the row encoding and `TABLE_SHIFT_CONST` to recover the requested base-1e9 decimal block.

## Risks

- Positional integrity is critical. Adding, removing, reordering, or duplicating any row would shift all subsequent `POW10_OFFSET_2` lookups and silently corrupt decimal conversion.
- Literal transcription errors are high impact and hard to notice locally because the file is generated-style numeric data with no semantic names per row.
- The chunk boundary splits bucket `idx = 127`; validation of that bucket requires the following chunk.
- The first line of the chunk starts mid-array and mid-bucket. Validation of bucket `idx = 125` requires preceding rows before index 80474.
- The table relies on compile-time array shape and aggregate initialization. A malformed row count or limb count would likely produce compile failures, but a valid wrong value would only appear as incorrect long-double formatting for narrow exponent/block combinations.

## Unresolved Cross-Chunk References

- The declaration and opening context of `POW10_SPLIT_2` are outside this chunk at line 35960.
- The closing delimiter of `POW10_SPLIT_2` is outside this chunk at line 120476.
- Bucket `idx = 125` starts before this chunk at table index 79409.
- Bucket `idx = 127` continues after this chunk through table index 83223.
- Full correctness depends on `POW10_OFFSET_2`, `MIN_BLOCK_2`, and the consumer logic in `float_to_string.h`, all outside the requested line range.


### chunk_7c2fe6db676c_0048 lines 118948-120478

# Chunk Research: chunk_7c2fe6db676c_0048

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 118948-120478

## Scope

This chunk is the final slice of `ryu_long_double_constants.h`. It starts in the middle of the generated `constexpr uint64_t POW10_SPLIT_2[][5]` initializer and runs through the end of that table plus the header's closing include-guard directive.

The `POW10_SPLIT_2` declaration begins at line 35960, with row 0 at line 35961. Using that row numbering, this chunk covers rows 82987-84514 inclusive, then the array terminator at line 120476 and `#endif // LLVM_LIBC_SRC___SUPPORT_RYU_LONG_DOUBLE_CONSTANTS_H` at line 120478. The final `POW10_OFFSET_2` entry visible near the top of the file is `84515`, so row 84514 is the last data row in the negative-exponent table.

From the top-level `POW10_OFFSET_2[130]` mapping, the covered rows span:

- the tail of offset bucket 127: rows 82987-83223, with bucket 127 starting at row 81942 and bucket 128 starting at row 83224.
- all of offset bucket 128: rows 83224-84514, ending immediately before sentinel/end offset 84515.

## APIs And Data Surface

This chunk contributes the final entries to:

```c++
constexpr uint64_t POW10_SPLIT_2[][5]
```

Each data line is a five-limb aggregate initializer compatible with `uint64_t[5]` and `UInt<MID_INT_SIZE>`, where this header defines `MID_INT_SIZE = 256 + 64`. Most rows are full five-limb values, while some final rows have leading zero limbs, for example lines 120455-120475. Those sparse rows are still real table entries, not padding.

The chunk also closes the public header surface:

```c++
};

#endif // LLVM_LIBC_SRC___SUPPORT_RYU_LONG_DOUBLE_CONSTANTS_H
```

No functions, classes, namespaces, macros, or type aliases are introduced in this range. The observable API effect is the completion of the `POW10_SPLIT_2` constant array and the syntactic completion of the include-guarded header.

## Control Flow

There is no executable control flow inside this chunk. All behavior is table-driven by consumers outside the file.

The relevant consumer is `sources/llvm-project/libc/src/__support/float_to_string.h`, which includes this header only when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` is defined. In table mode for negative exponents, `FloatToString::get_negative_block` computes:

```c++
idx = -exponent / IDX_SIZE;
p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx];
if (p >= POW10_OFFSET_2[idx + 1]) return 0;
val = POW10_SPLIT_2[p];
digits = mul_shift_mod_1e9(mantissa, val, shift_amount);
```

Rows in this chunk are therefore reached indirectly by long-double exponent bucket and requested 9-digit block after the decimal point. `is_lowest_block` uses the same `POW10_OFFSET_2` and `MIN_BLOCK_2` arithmetic to decide whether all later negative blocks are zero, and `zero_blocks_after_point` reads `MIN_BLOCK_2` for the first nonzero block.

## State And Data Effects

The chunk contains immutable compile-time data only. It performs no allocation, I/O, synchronization, mutation, or runtime initialization beyond normal constant emission.

The effective state is positional. Consumers do not name individual rows; they compute a row index `p`. As a result, row order and row count are part of the data contract. The closing brace at line 120476 fixes the inferred size of `POW10_SPLIT_2` at 84515 rows, matching the final offset sentinel.

The values affect decimal digit generation for long-double formatting in the mega-table configuration. A bad limb can silently produce incorrect formatted digits for specific long-double ranges while leaving compilation and most unrelated tests unaffected.

## Dependencies

This chunk depends on declarations and constants outside the line range:

- `uint64_t` from `hdr/stdint_proxy.h`.
- `size_t` from `<stddef.h>`.
- `TABLE_SHIFT_CONST = 120`, `IDX_SIZE = 128`, and `MID_INT_SIZE = 256 + 64`.
- `POW10_OFFSET_2[130]`, especially entries 127-129: `81942`, `83224`, and `84515`.
- `MIN_BLOCK_2[130]`, especially entries 127-128: `539` and `544`; entry 129 is a sentinel-style `0`.
- The opening `POW10_SPLIT_2[][5] = {` at line 35960.

Runtime consumers depend on `float_to_string.h`, `UInt<MID_INT_SIZE>`, `internal::mul_shift_mod_1e9`, and the Ryu Printf long-double conversion path.

## Risks And Invariants

The primary invariant is exact numeric fidelity. The rows are generated mathematical constants, and there is no local redundancy that would reveal a swapped digit or wrong limb.

Every row must remain exactly five `uint64_t`-compatible integer literals. Missing or extra limbs would fail compilation; wrong values with the right shape would compile and corrupt conversion output.

The final row count is critical. `POW10_OFFSET_2[129]` is the end sentinel `84515`, so the table must end after row 84514. Adding, deleting, or duplicating a row in this chunk would desynchronize the sentinel and all boundary checks that compare `p >= POW10_OFFSET_2[idx + 1]`.

The chunk begins mid-bucket and ends at the table boundary. The start boundary needs the previous chunk for continuity of bucket 127, while the end boundary must preserve the exact `};` and `#endif` structure. Accidentally moving the terminator or treating zero-heavy rows near the end as filler would break the header.

Large decimal literals use the existing `u` suffix style. Tooling that parses them as 32-bit integers, rewrites suffixes mechanically, or emits signed overflow-prone intermediates could damage the constants.

## Unresolved Cross-Chunk References

The declaration and most rows of `POW10_SPLIT_2` are outside this chunk, so this range is not independently compilable.

The previous chunk owns row 82986 and earlier rows in bucket 127. Continuity with that chunk is required to verify there is no gap or duplicate at line 118948.

The generator or derivation source for these constants is not visible here. Verifying that each five-limb row is the correct scaled power value requires full-table generation logic or upstream reference data.

The formatting entry points and tests that exercise these final rows live outside this header, mainly through `float_to_string.h` and libc printf/long-double conversion tests.

The relationship between this negative-exponent table and the earlier positive table `POW10_SPLIT` is visible only through shared constants and consumers; this chunk only confirms the negative table's final data and closure.

