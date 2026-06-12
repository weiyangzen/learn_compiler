# Research: sources/gcc/libgfortran/generated/minloc0_4_m4.c

## Purpose
- This generated runtime file implements full-array `MINLOC` for `UNSIGNED(4)` inputs with `INTEGER(4)` result coordinates.
- It provides `minloc0_4_m4`, `mminloc0_4_m4`, and `sminloc0_4_m4` as the unmasked, array-masked, and scalar-masked variants.

## Important APIs/Data Structures
- `gfc_array_m4 *array` describes `GFC_UINTEGER_4` element storage.
- `gfc_array_i4 *retarray` holds a rank-sized location vector of `GFC_INTEGER_4` outputs.
- `GFC_DESCRIPTOR_*` macros supply rank, extents, and strides; `GFC_DIMENSION_SET` shapes the return descriptor.
- The template uses `count[]`, `extent[]`, `sstride[]`, and `mstride[]` to simulate nested loops without recursive code generation.

## Control Flow
- The entry points reject rank zero, allocate the destination when missing, and optionally verify bounds and mask extents.
- Empty source extents produce all-zero locations immediately.
- `minloc0_4_m4` initializes the location vector to ones, seeds `minval` from the type-specific huge value, and scans the array. `back` makes equal minima prefer later coordinates.
- `mminloc0_4_m4` adds mask-kind decoding and only updates the winning coordinates when `*mbase` is true.
- `sminloc0_4_m4` handles scalar masks by either deferring to the unmasked scan or returning zeros.

## Dependencies
- `libgfortran.h` provides descriptors, runtime support, logical-mask conversion, and exported prototype annotations.
- `<assert.h>` is present from the generator template but not functionally important here.
- The specialization is compiled only when `HAVE_GFC_UINTEGER_4` and `HAVE_GFC_INTEGER_4` are available.

## Integration Points
- Lowered Fortran `MINLOC` calls on full `UNSIGNED(4)` arrays with default integer results resolve to these symbols.
- The functions fit into libgfortran’s shared descriptor ABI, including lazy allocation of `retarray->base_addr`.
- This file tracks the same generator as the rest of the `minloc0` family, so behavioral parity across kinds is intentional.

## Risks
- The masked numeric `back` loop again shows visible data-pointer motion without visible mask-pointer motion inside the innermost scan, which is suspicious enough to document.
- The reduction depends on exact stride metadata rather than contiguous-layout assumptions; unusual slices rely entirely on descriptor correctness.
- Generator-driven duplication means subtle template bugs can be replicated widely before being noticed.

## Test/Build Signals
- `export_proto` confirms that the three routines are part of the runtime ABI rather than file-local helpers.
- Useful regression tests should combine masks, `BACK`, equal minima, and non-contiguous arrays across multiple ranks.
- There is no file-local build logic or test harness; confidence comes from libgfortran’s intrinsic test suite.
