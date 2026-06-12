# Research: sources/gcc/libgfortran/generated/cshift0_c10.c

## Purpose
Implements a helper kernel for `CSHIFT` with a scalar shift value over `COMPLEX(10)` arrays.

## Important APIs/Data Structures
- Entry point `cshift0_c10(gfc_array_c10 *ret, const gfc_array_c10 *array, ptrdiff_t shift, int which)`.
- Descriptor stride/extent metadata for source and destination arrays.
- Uses `memcpy` for contiguous block copies.

## Control Flow
The function converts the Fortran dimension index to zero-based form and decides whether a blocked fast path is legal for contiguous higher-dimensional arrays. In blocked mode it folds earlier dimensions into a single long axis and scales the shift by the stride of the shifted dimension. Otherwise it records element strides for the chosen axis and all outer sections. It normalizes `shift` into `[0, len)` and then, for each section, either performs two contiguous `memcpy` block moves or element-by-element wrapped copying. A manual carry loop advances through the remaining dimensions.

## Dependencies
- Compiled only under `HAVE_GFC_COMPLEX_10`.
- Uses descriptor macros and `<string.h>` for block copies.

## Integration Points
- Called by higher-level `CSHIFT` dispatchers when the shift argument is scalar and the element type is `COMPLEX(10)`.
- Shares algorithm shape with other `cshift0_*` specializations, differing only in element type.

## Risks
- The blocked optimization depends on exact contiguity detection; a wrong decision would mis-shift data.
- `len == 0` is handled by shift normalization, but unusual zero-extent descriptors still rely on careful loop state.

## Test/Build Signals
- Build inclusion is gated by complex kind-10 support.
- Correctness tests should cover positive, negative, and oversized shifts plus contiguous and strided array layouts.
