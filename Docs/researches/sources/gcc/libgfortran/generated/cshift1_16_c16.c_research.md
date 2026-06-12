# Research: sources/gcc/libgfortran/generated/cshift1_16_c16.c

## Purpose
Provides the `INTEGER(16)` shift-array `CSHIFT` helper for `COMPLEX(16)` elements.

## Important APIs/Data Structures
- Entry point `cshift1_16_c16`.
- Data descriptors `gfc_array_c16` and shift descriptor `gfc_array_i16`.
- Cached section-rewind products `rs_ex`, `ss_ex`, `hs_ex`.

## Control Flow
The helper computes the shifted-axis stride and the outer traversal metadata for all three arrays. For each section it fetches a section-specific shift from the shift array, normalizes it with fast-path arithmetic before falling back to modulo when necessary, and then performs either contiguous wrapped block copies or strided element-by-element copies. The pointer triplet for result, source, and shift arrays advances together using the count/carry loop.

## Dependencies
- Requires `HAVE_GFC_COMPLEX_16` and `HAVE_GFC_INTEGER_16`.
- Uses shared descriptor support plus `<string.h>`.

## Integration Points
- Called from the `cshift1_16.c` dispatcher for complex kind-16 arrays.
- Shares calling assumptions with sibling typed vector-shift helpers: bounds already checked by the dispatcher.

## Risks
- A bug in the cached rewind products would desynchronize subsequent sections.
- Large element size increases the cost of falling back to strided element-wise copying.

## Test/Build Signals
- Build presence depends on both complex kind-16 and integer kind-16 support.
- Runtime tests should verify different shifts across sections and correct wraparound on noncontiguous arrays.
