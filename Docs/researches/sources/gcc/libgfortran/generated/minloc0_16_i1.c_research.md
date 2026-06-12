# Research: sources/gcc/libgfortran/generated/minloc0_16_i1.c

## Purpose
This generated file implements whole-array `MINLOC` for `INTEGER(1)` inputs with `INTEGER(16)` result indices. It exports `minloc0_16_i1`, `mminloc0_16_i1`, and `sminloc0_16_i1` for plain, array-masked, and scalar-masked forms.

## Important APIs/Data Structures
- `gfc_array_i1` is the source descriptor and `gfc_array_i16` is the one-dimensional result descriptor.
- `GFC_LOGICAL_4 back` controls tie-breaking: later equal minima win when true, first minima win when false.
- `count[]`, `extent[]`, `sstride[]`, `mstride[]`, and destination stride `dstride` manage the descriptor walk.
- `GFC_INTEGER_1_INFINITY`, `GFC_INTEGER_1_HUGE`, and optional `GFC_INTEGER_1_QUIET_NAN` come from the shared template even though integer builds normally use the huge-value path.

## Control Flow
`minloc0_16_i1` requires positive rank, allocates a rank-length result vector if needed, zeroes the output on any nonpositive extent, then initializes all indices to one and traverses the full array. It tracks the current minimum and updates result coordinates with one-based indices, using `<=` when `back` is true and `<` otherwise. `mminloc0_16_i1` delegates when `mask == NULL`, normalizes logical mask kinds with `GFOR_POINTER_TO_L1`, leaves the result zeroed until a masked element is selected, and updates coordinates only for true mask entries. `sminloc0_16_i1` is the scalar-mask wrapper that either calls the unmasked path or returns an all-zero location vector.

## Dependencies
The file depends on `libgfortran.h`, `assert.h`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and logical-mask descriptor helpers. Build-time availability is controlled by `HAVE_GFC_INTEGER_1` and `HAVE_GFC_INTEGER_16`.

## Integration Points
The exported symbols serve lowered Fortran `MINLOC(array [, mask] [, back])` calls where the array element kind is `INTEGER(1)` and the result kind is `INTEGER(16)`. The routines use libgfortran's standard descriptor ABI, including runtime allocation for deferred result descriptors.

## Risks
The `back` flag changes observable tie-breaking, so regressions can hide in duplicate-minimum cases. All-false masks intentionally produce zero indices rather than ones. Because the file is generated from a shared template, it still carries NaN-oriented branches that are mostly inert for ordinary integer builds and can confuse maintenance.

## Test/Build Signals
Successful compilation requires both `HAVE_GFC_INTEGER_1` and `HAVE_GFC_INTEGER_16`. Strong tests cover empty extents, duplicate minima with `back` true versus false, all-false masks, mixed logical mask kinds, and preallocated result descriptors under bounds checking.
