# Research: sources/gcc/libgfortran/generated/minloc0_16_m2.c

## Purpose
This file contains the generated whole-array `MINLOC` runtime for unsigned 2-byte integers with `INTEGER(16)` coordinates. It exports `minloc0_16_m2`, `mminloc0_16_m2`, and `sminloc0_16_m2`.

## Important APIs/Data Structures
- `gfc_array_m2` provides `GFC_UINTEGER_2` source storage, and `gfc_array_i16` stores the result vector.
- `back` selects whether equal unsigned minima update the stored location.
- Descriptor iteration depends on `count[]`, `extent[]`, `sstride[]`, optional `mstride[]`, and `dstride`.
- The template initializes the minimum from `GFC_UINTEGER_2_INFINITY` or `GFC_UINTEGER_2_HUGE`.

## Control Flow
The unmasked routine validates rank, allocates the rank-length destination vector if necessary, returns a zero vector for any empty extent, and otherwise scans the full array while tracking the smallest unsigned value. It writes one-based coordinates each time a winning value appears, using `<=` only when `back` is true. The masked routine adds mask extent validation and logical-kind normalization, then performs the same traversal but only for mask-true elements; if nothing is selected, the zeroed result remains unchanged. The scalar-mask wrapper delegates on true and zero-fills on false.

## Dependencies
It depends on `libgfortran.h`, `assert.h`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and `GFOR_POINTER_TO_L1`. Build availability is guarded by `HAVE_GFC_UINTEGER_2` and `HAVE_GFC_INTEGER_16`.

## Integration Points
The entry points are part of libgfortran's generated support for lowered `MINLOC` calls on unsigned 2-byte arrays with 16-byte result indices. Their allocation and descriptor behavior is consistent with the rest of the intrinsic runtime.

## Risks
Unsigned comparison semantics are the main behavior difference from the signed `i2` variant. Zero output for all-false masks is easy to miss if only unmasked tests exist. This source still depends on target support for 16-byte output indices.

## Test/Build Signals
The file should only compile when both supporting kind macros are present. Good test signals include unsigned ordering cases, duplicate minima with and without `back`, empty extents, all-false masks, and bounds-checked mask extent failures.
