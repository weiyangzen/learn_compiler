# Research: sources/gcc/libgfortran/generated/minloc1_4_s4.c

## Purpose
Generated libgfortran implementation of `MINLOC` for character arrays stored as `gfc_array_s4`, returning `INTEGER(4)` indices along the chosen reduction dimension. It implements unmasked, array-masked, and scalar-masked variants.

## Important APIs/Data Structures
- Entry points: `minloc1_4_s4`, `mminloc1_4_s4`, `sminloc1_4_s4`.
- Descriptors: `gfc_array_s4` source, `gfc_array_i4` result, `gfc_array_l1` mask, and `index_type` arrays for slice traversal.
- Character comparison helper: `compare_fcn`, which uses `memcmp` when the character unit is a byte and `memcmp_char4` otherwise.
- Runtime helpers: `GFC_DESCRIPTOR_RANK/EXTENT/STRIDE`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.

## Control Flow
- `minloc1_4_s4` validates `DIM`, computes the result descriptor without the reduced axis, allocates the result lazily, and traverses outer slices with `count[]`, `sstride[]`, and `dstride[]`.
- The inner reduction multiplies source strides by `string_len` and uses `compare_fcn` for lexical minimum selection; `back` determines whether equal strings keep the first or last match.
- `mminloc1_4_s4` normalizes logical masks to logical(1), seeds the comparison from the first true mask element, and returns zero when no element in a slice is selected.
- `sminloc1_4_s4` delegates to the unmasked implementation for true or absent scalar masks and otherwise fills the result descriptor with zero values.

## Dependencies
- Compiles only under `HAVE_GFC_UINTEGER_4` and `HAVE_GFC_INTEGER_4`.
- Depends on `libgfortran.h`, `<string.h>`, and `<assert.h>`.
- Relies on `gfc_charlen_type`, `memcmp`, and `memcmp_char4` for element comparison.

## Integration Points
- Exported for libgfortran's ABI-level `MINLOC` implementation on 4-byte character arrays.
- Uses the same generated multidimensional traversal skeleton as sibling numeric variants, but swaps in character-specific comparison logic.
- Integrates with shared bounds and descriptor checks from the runtime library.

## Risks
- Character stride math depends on `string_len`, so descriptor corruption can misalign every comparison in a slice.
- Lexical ordering follows raw runtime comparison helpers, which can be a subtle source of behavior differences across character kinds.
- The file is generated, so manual fixes should usually happen at the template source instead.

## Test/Build Signals
- Build success depends on the feature macros and export of the three symbols.
- Runtime diagnostics cover invalid dimensions, result-rank mismatches, logical mask-size rejection, and optional extent checks.
- No dedicated tests are included in the file.
