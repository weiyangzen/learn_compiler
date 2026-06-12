# Research: sources/gcc/libgfortran/intrinsics/spread_generic.c

## Purpose
Implements the `SPREAD` intrinsic for array and scalar sources, with typed fast paths and generic descriptor-walking fallbacks.

## Important APIs and Data Structures
- `spread_internal(...)`: generic engine for array sources.
- `spread_internal_scalar(...)`: simplified engine for scalar sources.
- `spread(...)` / `spread_scalar(...)`: dispatchers selecting typed helpers by descriptor type/size.
- `spread_char`, `spread_char4`, `spread_char_scalar`, `spread_char4_scalar`: character-specialized exports.
- Descriptor metadata such as rank, extents, byte strides, and type-size tags determine dispatch and iteration.

## Control Flow
For array sources, the generic path computes the result rank as `source rank + 1`, validates `ALONG`, optionally allocates and populates the result descriptor, then iterates through source elements while copying each element `NCOPIES` times along the inserted axis. For scalar sources, the helper only needs to allocate or validate a rank-one result and then repeat the same source bytes into each slot. Public dispatchers first try specialized typed implementations based on `GFC_DTYPE_TYPE_SIZE`, then fall back to alignment-based size dispatch, and finally to the fully generic byte-copy loops.

## Dependencies
- `libgfortran.h` for descriptors, runtime errors, type tags, alignment macros, and typed spread helper prototypes supplied elsewhere.
- `string.h` for `memcpy`.

## Integration Points
The file sits at the center of frontend lowering for `SPREAD`. It expects result descriptors to be either unset or already initialized, and it cooperates with a larger family of generated typed helper functions such as `spread_i4`, `spread_r8`, and complex variants.

## Risks
- The code contains architecture-sensitive dispatch hacks because descriptors track element size, not full kind identity; `_Float128` and `long double` collisions are explicitly called out.
- Manual rank/stride rewriting is error-prone, especially when `ALONG` inserts the new axis in the middle of noncontiguous arrays.
- Generic fallbacks may hide performance cliffs on unaligned or exotic element types.

## Test/Build Signals
Key signals are typed fast-path selection, scalar vs. array behavior, alignment-triggered fallback, and bounds-check errors for bad result extents or invalid `ALONG`. Platforms with multiple same-size real kinds are especially important because the file documents a known descriptor limitation.
