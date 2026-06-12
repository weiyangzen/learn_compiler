# Research: sources/gcc/libgfortran/generated/minloc0_16_s4.c

## Purpose
This generated source implements whole-array `MINLOC` for character kind-4 arrays with `INTEGER(16)` result coordinates. It exports `minloc0_16_s4`, `mminloc0_16_s4`, and `sminloc0_16_s4`.

## Important APIs/Data Structures
- `gfc_array_s4` describes the character array and `gfc_array_i16` stores the coordinate vector.
- `gfc_charlen_type len` is an explicit argument and scales source strides by element length.
- `compare_fcn` chooses between `memcmp` and `memcmp_char4`, with kind-4 storage normally using the `memcmp_char4` path.
- `back`, `count[]`, `extent[]`, `sstride[]`, `mstride[]`, and `dstride` define tie-breaking and descriptor traversal.

## Control Flow
The unmasked reducer validates rank, allocates or checks the rank-length result vector, zeroes it for empty extents, initializes coordinates to one, and then scans every character element by comparing the current string against the saved `minval` pointer. `back` controls whether equal strings can replace the current location. The masked reducer adds logical-mask normalization, extent checks, zero-initialized output, and masked element selection. The scalar-mask wrapper either delegates or returns zeros immediately. As in the kind-1 character file, `HAVE_BACK_ARG` is defined so the wrappers always preserve `back`.

## Dependencies
It depends on `libgfortran.h`, `stdlib.h`, `string.h`, `limits.h`, `assert.h`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `compile_options.bounds_check`, `memcmp_char4`, and `GFOR_POINTER_TO_L1`. Build support is gated by `HAVE_GFC_UINTEGER_4 && HAVE_GFC_INTEGER_16`.

## Integration Points
These entry points are part of libgfortran's lowered intrinsic runtime for `MINLOC` on kind-4 character arrays with 16-byte result indices. The caller must supply the character length explicitly in addition to the descriptors.

## Risks
Character comparison correctness depends on `memcmp_char4` semantics and consistent element length handling. Strides are length-scaled, so descriptor mistakes are more damaging than in numeric variants. Performance can degrade for long strings because every comparison may inspect many code units.

## Test/Build Signals
Compilation should be conditional on kind-4 character support and 16-byte integer results. Good tests include lexicographic ordering for equal prefixes, duplicate minima with both `back` settings, all-false masks, empty extents, and varying `len` values.
