# Research: sources/gcc/libgfortran/generated/cshift1_16_i16.c

## Purpose
This generated leaf kernel implements the one-dimensional section rotation used by the Fortran `CSHIFT` intrinsic for `integer storage` elements stored as `GFC_INTEGER_16` values, with a `16`-byte shift descriptor. It does not allocate descriptors or perform bounds validation; it assumes a higher-level caller has already prepared `ret`, `array`, and `h`.

## Important APIs/Data Structures
The file exports `cshift1_16_i16` and operates directly on `gfc_array_i16` descriptors plus a shift array whose element kind matches `GFC_INTEGER_16`. Core runtime structures and macros come from `libgfortran.h`, especially `index_type`, `GFC_MAX_DIMENSIONS`, `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, and the `unlikely` branch hint; `<string.h>` supplies `memcpy` for the contiguous fast path.

## Control Flow
The function converts the optional `pwhich` argument into a zero-based dimension index, scans descriptor metadata to isolate the shifted dimension, and precomputes section strides and extent products for every outer dimension. It then walks every section with a manual odometer loop, normalizes each shift value into the `[0, len)` range, performs either a two-`memcpy` circular copy for contiguous data or an element-by-element wraparound copy for strided data, and finally advances or rewinds pointers as section counters roll over.

## Dependencies
This implementation depends on descriptor metadata being valid before entry and on the caller never invoking it for a zero-sized shifted extent, because the modulo normalization path assumes `len > 0`. It also depends on the compile-time guard `HAVE_GFC_INTEGER_16` together with `HAVE_GFC_INTEGER_16` so the specialized scalar and shift kinds both exist in the build.

## Integration Points
The file is shaped as a reusable kernel entry point rather than a top-level intrinsic wrapper: it receives fully typed array descriptors, reads the shift values from `h`, and writes directly into the already-instantiated result descriptor. No wrapper, allocator, or character-length adaptation logic is present in this file, so those responsibilities are integrated elsewhere.

## Risks
The main maintenance risk is duplication across many generated kind combinations, because any algorithmic fix to the odometer walk, shift normalization, or contiguous-copy shortcut has to be regenerated consistently for every sibling file. There is also a correctness dependency on callers honoring the “bounds checking already done” contract; a direct call with mismatched ranks, extents, or zero-length sections would bypass the safety checks seen in the generic wrappers.

## Test/Build Signals
The strongest build signal is the file-level guard `HAVE_GFC_INTEGER_16` and `HAVE_GFC_INTEGER_16`, which makes this object disappear on targets that lack either kind. There are no local assertions or tests in the file, so runtime confidence comes from successful libgfortran builds and from exercising both the contiguous `memcpy` path and the strided element-copy path through higher-level intrinsic tests.
