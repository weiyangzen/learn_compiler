# Research: sources/gcc/libgfortran/generated/eoshift1_16.c

## Purpose
This generated file implements the libgfortran runtime entry for the Fortran `EOSHIFT` intrinsic when the shift array elements have kind `GFC_INTEGER_16`. Unlike `CSHIFT`, it shifts a section and fills the vacated region from either an explicit boundary value or a default filler payload supplied by the wrapper.

## Important APIs/Data Structures
The private worker `eoshift1` operates on generic `gfc_array_char` descriptors so one implementation can serve arbitrary element sizes, and the file exports `eoshift1_16, eoshift1_16_char, eoshift1_16_char4` to cover plain, character, and `char4` entry points. Important runtime facilities are `GFC_DTYPE_COPY`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_EXTENT`, `bounds_equal_extents`, `bounds_reduced_extents`, `size0`, `xmallocarray`, plus `memcpy` and `memset` from `<string.h>`.

## Control Flow
The worker computes `size`, converts `pwhich` into a zero-based dimension, allocates `ret` if needed, and validates both result and shift descriptor shapes before returning early on empty arrays. For each section, it derives `delta = min(abs(sh), len)`, chooses the surviving source block and destination offset based on shift sign, copies the live region with either one block `memcpy` or a strided loop, and then fills the exposed slots from `pbound` if present or from the wrapper-supplied default filler (`"\0"`, ASCII space, or `gfc_char4_t` space).

## Dependencies
The implementation depends on valid descriptor metadata from the caller and on the compile guard `HAVE_GFC_INTEGER_16` so the requested shift kind exists on the target. It also depends on callers passing a `pbound` payload whose element width matches `GFC_DESCRIPTOR_SIZE(array)` when a nondefault boundary fill is requested.

## Integration Points
This file is the full top-level runtime wrapper for one `EOSHIFT` shift-kind family: `eoshift1_16` uses a zero-byte default filler for noncharacter data, `eoshift1_16_char` uses an ASCII space, and `eoshift1_16_char4` uses a `gfc_char4_t` space while all three delegate into the same worker. Because the worker is byte-oriented, the same descriptor machinery can serve numeric and character arrays without separate typed helper files.

## Risks
The largest semantic risk is boundary-fill correctness, because the worker combines sign-dependent source offsets with optional external fill data and two different default filler encodings. Another risk is that the algorithm clamps oversized shifts to `len` instead of using modulo arithmetic, which is correct for `EOSHIFT` but easy to confuse with the circular behavior of the sibling `CSHIFT` implementation during maintenance.

## Test/Build Signals
This translation unit only appears when `HAVE_GFC_INTEGER_16` is defined, and successful builds also exercise the exported wrapper signatures for plain, character, and `char4` callers. The file has no embedded assertions, so meaningful validation comes from runtime tests that cover positive and negative shifts, oversized shifts, explicit `BOUND` values, default fillers, auto-allocation of `ret`, and noncontiguous section copies.
