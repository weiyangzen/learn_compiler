# Research: sources/gcc/libgfortran/generated/minloc0_16_m8.c

## Purpose
This source implements the generated whole-array `MINLOC` runtime for unsigned 8-byte integers with `INTEGER(16)` result indices. It exports `minloc0_16_m8`, `mminloc0_16_m8`, and `sminloc0_16_m8`.

## Important APIs/Data Structures
- `gfc_array_m8` exposes `GFC_UINTEGER_8` source data and `gfc_array_i16` stores result coordinates.
- The result vector length is the source rank, with one-based indexing.
- `back` switches tie-breaking between first and last equal minima.
- `count[]`, `extent[]`, `sstride[]`, `mstride[]`, and `dstride` manage traversal.

## Control Flow
The unmasked path validates rank, allocates the destination vector if `retarray->base_addr` is null, returns zeros for empty extents, and otherwise scans every element while tracking the current unsigned minimum. When a winning element is found, it writes `count[n] + 1` into each coordinate slot. The masked path adds mask normalization and extent checks, initializes the result to zero so all-false masks stay zero, and only compares elements whose mask bit is set. The scalar-mask helper delegates on true and immediately returns zeros on false.

## Dependencies
The implementation depends on `libgfortran.h`, `assert.h`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and `GFOR_POINTER_TO_L1`. Build gates are `HAVE_GFC_UINTEGER_8` and `HAVE_GFC_INTEGER_16`.

## Integration Points
These exported entry points are used by lowered Fortran `MINLOC` operations over unsigned 8-byte arrays when the requested result kind is 16. They use the same descriptor ABI and allocation pattern as other libgfortran intrinsic helpers.

## Risks
Unsigned comparison must remain correct across large values that would look negative in signed form. Like the other `_16_` variants, portability depends on 16-byte result support. The descriptor walk is generic and therefore sensitive to stride or extent corruption from callers.

## Test/Build Signals
Compilation should be conditional on the two kind macros. Strong tests cover unsigned ordering, duplicate minima with each `back` value, empty extents, all-false masks, and preallocated outputs under bounds checking.
