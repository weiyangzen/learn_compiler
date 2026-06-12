# Research: sources/gcc/libgfortran/generated/minloc0_16_m1.c

## Purpose
This file implements whole-array `MINLOC` for unsigned `INTEGER(1)`-style data (`gfc_array_m1`) while returning `INTEGER(16)` coordinates. It exports `minloc0_16_m1`, `mminloc0_16_m1`, and `sminloc0_16_m1`.

## Important APIs/Data Structures
- `gfc_array_m1` exposes `GFC_UINTEGER_1` elements, and `gfc_array_i16` stores the result vector.
- `back` determines whether later equal unsigned minima replace earlier ones.
- The descriptor walk uses `count[]`, `extent[]`, `sstride[]`, `mstride[]`, and `dstride`.
- The template initializes the running minimum from `GFC_UINTEGER_1_INFINITY` or `GFC_UINTEGER_1_HUGE`.

## Control Flow
The unmasked routine allocates a rank-length destination vector, rejects rank zero, returns all zeros on empty extents, then initializes indices to one and scans every unsigned element. On each winning minimum it stores one-based coordinates. The masked routine delegates on `mask == NULL`, normalizes the logical mask kind, checks mask extents when bounds checking is enabled, and only updates from positions where the mask is true, leaving zeros if no position is selected. The scalar-mask wrapper delegates on true and returns a zero vector on false.

## Dependencies
It uses `libgfortran.h`, `assert.h`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and `GFOR_POINTER_TO_L1`. Compilation requires `HAVE_GFC_UINTEGER_1` and `HAVE_GFC_INTEGER_16`.

## Integration Points
These symbols are part of the generated intrinsic runtime used by lowered `MINLOC` calls over unsigned kind-1 storage with `KIND=16` results. The interface follows the usual libgfortran descriptor ABI.

## Risks
The semantics are unsigned, so comparisons differ from the signed `i1` variant even though the control flow is the same. All-false masks return zeros by design. Because the result kind is 16 bytes, target support still matters even though the source element size is only one byte.

## Test/Build Signals
Compilation should occur only when unsigned kind-1 and 16-byte integer support are both enabled. Relevant tests cover unsigned ordering, repeated minima with `back` true and false, empty extents, all-false masks, and bounds-checked mask extent mismatches.
