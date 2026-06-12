# Research: sources/gcc/libgfortran/generated/minloc1_16_m16.c

## Purpose
This file is the `UNSIGNED INTEGER(16)` instantiation of the dimension-reducing `MINLOC` helper, producing `INTEGER(16)` location results. It exports `minloc1_16_m16`, `mminloc1_16_m16`, and `sminloc1_16_m16`.

## Important APIs/data structures
- `gfc_array_m16` supplies source descriptor metadata and `const GFC_UINTEGER_16 *` payload access.
- `gfc_array_i16` is the reduced-rank destination descriptor.
- Shared iteration arrays track slice position, source strides, result strides, and mask strides.
- Sentinel setup uses `GFC_UINTEGER_16_INFINITY` or `GFC_UINTEGER_16_HUGE`.

## Control flow
- `minloc1_16_m16` checks `DIM`, extracts the reduction-axis stride/length, and computes reduced extents for the output descriptor.
- It allocates result storage on demand and then iterates over each slice remaining after dimension removal.
- Within each slice, it scans for the minimum unsigned 16-byte value and stores the 1-based position; empty reductions produce zero.
- `mminloc1_16_m16` adds array-mask gating and keeps zero when no element in the slice passes the mask.
- `sminloc1_16_m16` uses scalar-mask short-circuit semantics identical to the other numeric instantiations.

## Dependencies
- `libgfortran.h` for descriptor access, allocation, runtime diagnostics, and mask normalization.
- `<assert.h>` from the generated template.

## Integration points
- Used where the front end lowers `MINLOC` over 16-byte unsigned integer arrays.
- Fits into the common `minloc1_16_*` generated family, meaning behavioral changes should remain aligned with other unsigned and signed variants.
- Depends on the runtime logical mask ABI for `mminloc` and `sminloc`.

## Risks
- The combination of 16-byte unsigned source elements and 16-byte signed results increases the chance of subtle ABI assumptions around alignment and descriptor sizing.
- Manual pointer rewinds can become difficult to debug on strided array sections.
- This file is generated; isolated fixes risk being overwritten or drifting from sibling variants.

## Test/build signals
- Compiled only when `HAVE_GFC_UINTEGER_16` and `HAVE_GFC_INTEGER_16` are available.
- Good coverage includes equal-minimum ties, all-false array masks, scalar false masks, and dimension-removal shape checks on multi-rank arrays.
- Runtime errors on invalid `DIM` and funny-sized logical masks are explicit negative-path signals.
