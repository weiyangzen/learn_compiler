# Research: sources/gcc/libgfortran/generated/minloc0_16_m16.c

## Purpose
This generated source implements whole-array `MINLOC` for unsigned 16-byte integers, returning `INTEGER(16)` coordinates. It provides `minloc0_16_m16`, `mminloc0_16_m16`, and `sminloc0_16_m16`.

## Important APIs/Data Structures
- `gfc_array_m16` contains `GFC_UINTEGER_16` data and `gfc_array_i16` contains the result vector.
- The output vector has one entry per source dimension and stores one-based locations.
- `back` changes equal-minimum tie resolution.
- Descriptor iteration uses `count[]`, `extent[]`, `sstride[]`, optional `mstride[]`, and `dstride`.

## Control Flow
`minloc0_16_m16` rejects rank-zero inputs, allocates a rank-length result vector when needed, zeros the result if any extent is empty, then walks the entire array while tracking the current unsigned minimum. Winning elements overwrite the coordinate vector using one-based indices; `back` decides whether equality is enough to replace the current answer. `mminloc0_16_m16` adds mask normalization and extent checking, only considers masked-in elements, and leaves the result zero when no masked element is valid. `sminloc0_16_m16` is the scalar-mask adapter that either delegates or returns zeros.

## Dependencies
The file relies on `libgfortran.h`, `assert.h`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and `GFOR_POINTER_TO_L1`. Build gating is `HAVE_GFC_UINTEGER_16 && HAVE_GFC_INTEGER_16`.

## Integration Points
The exported routines are used when the compiler lowers `MINLOC` for unsigned 16-byte integer arrays and expects a 16-byte index result. They fit directly into libgfortran's generated intrinsic dispatch layer.

## Risks
Both the source kind and result kind are highly target dependent, so portability is narrower than for small integer variants. Unsigned ordering must remain distinct from signed ordering. The descriptor-driven scan can silently misbehave if a sliced array exposes wrong strides or extents.

## Test/Build Signals
Expected build signal is conditional compilation only on targets with both 16-byte unsigned and signed integer support. Good tests cover empty extents, repeated minima with both `back` settings, all-false masks, noncontiguous descriptors, and mask extent mismatches under bounds checking.
