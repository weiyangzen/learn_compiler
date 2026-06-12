# Research: sources/gcc/libgfortran/generated/cshift0_c17.c

## Purpose
Implements the scalar-shift circular-shift helper for `COMPLEX(17)` arrays.

## Important APIs/Data Structures
- Entry point `cshift0_c17`.
- Descriptor-based stride, extent, and rank metadata.
- `memcpy` fast path for contiguous copies.

## Control Flow
The routine converts `which` to zero-based indexing, checks whether blocked flattening is possible for contiguous arrays, and computes the effective section length and strides. It reduces the scalar shift to an in-range wrapped value, then processes each section either by two contiguous block moves or by element-wise wrapped copying. The outer dimensions are traversed with a manual counter/carry loop.

## Dependencies
- Guarded by `HAVE_GFC_COMPLEX_17`.
- Depends on `libgfortran.h` descriptors and `<string.h>`.

## Integration Points
- Supports higher-level `CSHIFT` dispatch for the nonstandard complex kind 17 with scalar `SHIFT`.
- Likely paired with kind-17 configuration support such as the real-17 handling visible in `configure.ac`.

## Risks
- Nonstandard kind-17 support is inherently more target-sensitive.
- The algorithm assumes descriptors for both arrays are already shape-compatible.

## Test/Build Signals
- Build success indicates kind-17 complex support exists.
- Tests should focus on wrapped shifts, zero-length dimensions, and both contiguous and noncontiguous arrays.
