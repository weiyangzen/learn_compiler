# Research: sources/gcc/libgfortran/generated/cshift1_16.c

## Purpose
Implements the main `CSHIFT` runtime entry point when the `SHIFT` array elements are `INTEGER(16)`, including generic character handling and dispatch to typed helpers.

## Important APIs/Data Structures
- Internal worker `cshift1(...)` operating on `gfc_array_char` plus a shift array `gfc_array_i16`.
- Exported wrappers `cshift1_16`, `cshift1_16_char`, and `cshift1_16_char4`.
- Descriptor utilities such as `size0`, `GFC_DTYPE_TYPE_SIZE`, `GFC_DTYPE_COPY`, `bounds_equal_extents`, and `bounds_reduced_extents`.
- Typed helper dispatch targets like `cshift1_16_i1`, `cshift1_16_r8`, `cshift1_16_c4`, and related variants.

## Control Flow
The internal `cshift1` function validates `DIM`, allocates or bounds-checks the result descriptor, and verifies that the `SHIFT` array has the reduced extents expected by Fortran `CSHIFT`. It then checks the runtime element type size and dispatches to specialized typed helpers for logical, integer, real, or complex arrays whenever possible. If no typed helper applies, it falls back to a byte-oriented generic path that copies elements of size `GFC_DESCRIPTOR_SIZE(array)` using either block `memcpy` or per-element `memcpy`, normalizing each per-section shift from the shift array. The three exported wrappers all forward into `cshift1`, with the `_char` variants only adapting hidden length arguments from Fortran character calling conventions.

## Dependencies
- Compiled when `HAVE_GFC_INTEGER_16` is available.
- Depends on many typed `cshift1_16_*` helpers and descriptor/runtime support from `libgfortran.h`.

## Integration Points
- Central dispatcher for `CSHIFT(array, shift_array, dim)` when the shift array kind is integer*16.
- Bridges generic character ABI entry points and typed numeric/complex helper kernels.

## Risks
- Dispatch correctness depends on `GFC_DTYPE_TYPE_SIZE` matching the helper naming scheme.
- The generic fallback copies raw bytes, so element-size or descriptor inconsistencies would corrupt data.
- Bounds logic for the reduced `SHIFT` array is critical; if wrong, per-section shifts will desynchronize from array sections.

## Test/Build Signals
- Build success requires kind-16 integer support and all referenced helper prototypes to link.
- Bounds-check runs should catch invalid `DIM`, mismatched result shapes, and wrong `SHIFT` extents.
- Good runtime coverage includes typed dispatch cases, generic character paths, and per-section varying shifts.
