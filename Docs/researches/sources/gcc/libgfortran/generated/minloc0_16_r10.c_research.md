# Research: sources/gcc/libgfortran/generated/minloc0_16_r10.c

## Purpose
This generated file implements whole-array `MINLOC` for `REAL(10)` arrays with `INTEGER(16)` result coordinates. It exports `minloc0_16_r10`, `mminloc0_16_r10`, and `sminloc0_16_r10`.

## Important APIs/Data Structures
- `gfc_array_r10` is the source descriptor and `gfc_array_i16` is the rank-length result descriptor.
- `back` governs whether later equal minima can replace earlier ones.
- `count[]`, `extent[]`, `sstride[]`, `mstride[]`, and `dstride` track the multidimensional scan.
- `GFC_REAL_10_INFINITY`, `GFC_REAL_10_HUGE`, and `GFC_REAL_10_QUIET_NAN` control initial minimum selection and NaN-aware bootstrap logic.

## Control Flow
`minloc0_16_r10` checks for positive rank, allocates or validates the result vector, zeroes the answer for any empty extent, then initializes the output to ones and scans all elements. When `GFC_REAL_10_QUIET_NAN` is available, the generated `fast` branch searches for the first ordered baseline before the ordinary comparison loop; after that, `back` decides whether equality updates the location. `mminloc0_16_r10` adds mask extent validation and logical-kind normalization, updates only on true mask elements, and leaves the result zero if the mask selects nothing. `sminloc0_16_r10` delegates on true scalar masks and returns zeros on false.

## Dependencies
The file uses `libgfortran.h`, `assert.h`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and `GFOR_POINTER_TO_L1`. Build-time availability requires both `HAVE_GFC_REAL_10` and `HAVE_GFC_INTEGER_16`.

## Integration Points
These symbols are runtime targets for lowered `MINLOC` calls on `REAL(10)` arrays with 16-byte result indices. They share libgfortran's descriptor ABI and optional runtime allocation behavior.

## Risks
`REAL(10)` support is target dependent, and NaN handling is more subtle than in integer variants because the bootstrap branch exists to avoid starting from an unordered value. `back` changes tie handling for equal finite minima. Masked traversal can return the all-zero vector when no element is selected, which differs from the unmasked default initialization to ones.

## Test/Build Signals
Builds should only appear on targets with both `REAL(10)` and `INTEGER(16)` support. Good tests cover NaN-containing inputs, duplicate finite minima under both `back` settings, empty extents, all-false masks, and bounds-checked mask extent mismatches.
