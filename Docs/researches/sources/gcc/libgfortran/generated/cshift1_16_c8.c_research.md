# Research: sources/gcc/libgfortran/generated/cshift1_16_c8.c

## Purpose
Provides per-section `CSHIFT` for `COMPLEX(8)` arrays with `INTEGER(16)` shift values.

## Important APIs/Data Structures
- Entry point `cshift1_16_c8`.
- Data descriptors `gfc_array_c8` and shift descriptor `gfc_array_i16`.
- Cached stride-times-extent products for source, result, and shift-array rewinds.

## Control Flow
The helper computes the shifted-axis stride and all outer section metadata, then iterates section by section. Each section consumes one shift value from the reduced-rank shift array, normalizes it with a fast negative-shift adjustment plus modulo fallback, and applies the wrapped copy. Contiguous data uses two `memcpy` operations; strided data falls back to wrapped element-wise copies. Pointer advancement for all arrays uses the same manual counter logic as the sibling helpers.

## Dependencies
- Enabled by `HAVE_GFC_COMPLEX_8` together with `HAVE_GFC_INTEGER_16`.
- Uses `<string.h>` and common descriptor support.

## Integration Points
- Invoked from `cshift1_16.c` for complex kind-8 arrays.
- Relies on the dispatcher for bounds checks and generic Fortran argument normalization.

## Risks
- The shift array’s rank-reduced traversal must remain exactly synchronized with the data sections.
- Performance drops sharply on noncontiguous layouts because the helper leaves the `memcpy` fast path.

## Test/Build Signals
- Linkage from `cshift1_16.c` is a key build signal.
- Useful tests include heterogeneous per-section shifts, negative shifts, and non-unit strides.
