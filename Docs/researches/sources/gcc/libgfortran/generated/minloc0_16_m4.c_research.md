# Research: sources/gcc/libgfortran/generated/minloc0_16_m4.c

## Purpose
This generated file implements whole-array `MINLOC` for unsigned 4-byte integers with `INTEGER(16)` result coordinates. It provides `minloc0_16_m4`, `mminloc0_16_m4`, and `sminloc0_16_m4`.

## Important APIs/Data Structures
- `gfc_array_m4` is the source descriptor over `GFC_UINTEGER_4` values.
- `gfc_array_i16` is the destination descriptor, always treated as a rank-1 coordinate vector.
- `back` controls whether later equal minima replace the current answer.
- `count[]`, `extent[]`, `sstride[]`, `mstride[]`, and `dstride` are the key traversal structures.

## Control Flow
`minloc0_16_m4` allocates or validates the destination vector, zeroes the result when any extent is empty, initializes one-based coordinates, and scans the whole unsigned array with descriptor strides. It updates the coordinate vector whenever a better minimum appears, or on equality when `back` is true. `mminloc0_16_m4` adds mask-kind normalization, mask extent checks, and masked traversal semantics, leaving the output at zero if no element is selected. `sminloc0_16_m4` is the scalar-mask helper that either delegates or returns a zero vector.

## Dependencies
Dependencies are `libgfortran.h`, `assert.h`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and `GFOR_POINTER_TO_L1`. The file builds only when `HAVE_GFC_UINTEGER_4` and `HAVE_GFC_INTEGER_16` are defined.

## Integration Points
These routines are linked into libgfortran's intrinsic dispatch for `MINLOC` on unsigned 4-byte arrays with 16-byte index results. They share the same descriptor and allocation conventions as the neighboring generated variants.

## Risks
The unsigned ordering contract is the key semantic distinction from signed integer variants. A preallocated result descriptor with the wrong extent will only be caught when bounds checking is enabled. Output kind 16 also narrows portability.

## Test/Build Signals
Expected build behavior is conditional compilation behind the relevant `HAVE_GFC_*` macros. Valuable tests include unsigned minima cases, repeated minima under both `back` settings, empty extents, all-false masks, and noncontiguous descriptor traversal.
