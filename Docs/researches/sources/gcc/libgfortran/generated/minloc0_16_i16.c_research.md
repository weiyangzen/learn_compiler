# Research: sources/gcc/libgfortran/generated/minloc0_16_i16.c

## Purpose
This source implements whole-array `MINLOC` for `INTEGER(16)` arrays, returning `INTEGER(16)` coordinates. It provides the unmasked `minloc0_16_i16`, masked `mminloc0_16_i16`, and scalar-mask `sminloc0_16_i16` entry points.

## Important APIs/Data Structures
- `gfc_array_i16` is used for both the source descriptor and the result descriptor.
- The result is always a rank-1 vector whose length equals the source rank.
- `back` determines whether ties are resolved toward the last matching minimum or the first.
- `count[]`, `extent[]`, `sstride[]`, `mstride[]`, and `dstride` are the core traversal state.

## Control Flow
The unmasked routine checks for rank greater than zero, allocates the result vector if `base_addr` is null, returns zeros for any empty extent, and otherwise initializes indices to one before scanning every element. The current minimum starts at `GFC_INTEGER_16_INFINITY` or `GFC_INTEGER_16_HUGE`, then updates whenever the template's comparison says the new element wins. The masked routine adds logical-mask normalization and extent matching, starts the output at zeros so all-false masks remain zero, and only considers elements whose mask bit is true. The scalar-mask routine delegates when the scalar is true and emits a zero vector when it is false.

## Dependencies
It uses `libgfortran.h`, `assert.h`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and `GFOR_POINTER_TO_L1`. Compilation requires `HAVE_GFC_INTEGER_16`.

## Integration Points
These symbols are part of libgfortran's lowered intrinsic runtime for `MINLOC` on 16-byte integers. They participate in the same descriptor allocation and bounds-checking protocol as other generated intrinsic helpers.

## Risks
This variant is especially sensitive to platform support for 16-byte integers. Tie-breaking behavior depends entirely on `back`, and a wrong comparison operator would silently change results. Very large ranks or incorrect descriptor strides would corrupt the coordinate vector because every stored location is computed from the descriptor walk.

## Test/Build Signals
Builds should only occur where `HAVE_GFC_INTEGER_16` is available. Useful runtime signals include rank-zero rejection, empty-extent zero returns, duplicate minima with both `back` settings, all-false masks, and preallocated output descriptors checked under `-fbounds-check` style runtime configuration.
