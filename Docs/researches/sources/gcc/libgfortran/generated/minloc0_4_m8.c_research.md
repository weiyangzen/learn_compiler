# Research: sources/gcc/libgfortran/generated/minloc0_4_m8.c

## Purpose
- This specialization implements generated `MINLOC` support for `UNSIGNED(8)` arrays and returns the winning coordinate vector as `INTEGER(4)`.
- The public routines are `minloc0_4_m8`, `mminloc0_4_m8`, and `sminloc0_4_m8`.

## Important APIs/Data Structures
- `gfc_array_m8 *array` describes the source `GFC_UINTEGER_8` array.
- `gfc_array_i4 *retarray` is a rank-1 result descriptor sized to the source rank.
- `count[]`, `extent[]`, and stride arrays capture the current multidimensional position and pointer increments.
- Mask handling uses `gfc_array_l1 *mask`, `GFC_DESCRIPTOR_SIZE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, and `GFOR_POINTER_TO_L1`.

## Control Flow
- All entry points enforce positive rank and either allocate or validate the output descriptor.
- Non-positive extents short-circuit to zeros.
- `minloc0_4_m8` scans the array manually, tracks the smallest observed `GFC_UINTEGER_8`, and writes one-based coordinates. `back` controls whether equal values replace the current answer.
- `mminloc0_4_m8` skips masked-off elements and preserves the all-zero result when no element is selected.
- `sminloc0_4_m8` is a thin wrapper for scalar-mask semantics.

## Dependencies
- `libgfortran.h` supplies the descriptor ABI, runtime error paths, allocation helpers, and symbol export macros.
- `<assert.h>` is included by template convention.
- Compilation is conditioned on `HAVE_GFC_UINTEGER_8 && HAVE_GFC_INTEGER_4`.

## Integration Points
- This file is one concrete lowering target for Fortran `MINLOC` on `UNSIGNED(8)` arrays returning default integer locations.
- It interoperates with caller-owned descriptors in the standard libgfortran reduction style.
- Any template-level change to `minloc0` behavior is likely to affect this file and its siblings in lockstep.

## Risks
- The masked numeric `BACK` path still appears to desynchronize `base` and `mbase` inside the inner loop, making it the main correctness concern in this specialization.
- The pointer-rewind logic at dimension boundaries is terse and not self-checking, so incorrect strides can quietly produce bad coordinates.
- Wide unsigned kinds can see less routine test coverage than common integer or real paths.

## Test/Build Signals
- `export_proto` advertises all three helpers to the wider runtime.
- Test coverage should include masked scans with no true elements, duplicate minima with `BACK=.TRUE.`, and strided subsection descriptors.
- The specialization is only emitted on targets with an 8-byte unsigned runtime kind and default 4-byte integer results.
