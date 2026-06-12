# Research: sources/gcc/libgfortran/generated/maxloc0_4_r16.c

## Purpose
Implements MAXLOC for `REAL(16)` arrays with `INTEGER(4)` coordinate results. It is the quad-precision floating-point specialization in the 32-bit result family.

## Important APIs/Data Structures
- Entry points: `maxloc0_4_r16`, `mmaxloc0_4_r16`, `smaxloc0_4_r16`.
- Descriptors: `gfc_array_r16` source, `gfc_array_i4` destination, `gfc_array_l1` mask.
- Core state: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, and `maxval` as `GFC_REAL_16`.
- Runtime surface includes descriptor macros, allocation, bounds helpers, and logical mask conversion helpers.

## Control Flow
- Rejects rank-0 descriptors, allocates the destination vector lazily, and returns zeros if any source extent is empty.
- Initializes the unmasked result to one-based coordinates and traverses the array with explicit counter/stride rollback logic.
- Floating-point comparison starts from `-GFC_REAL_16_INFINITY` or `-GFC_REAL_16_HUGE`.
- If `GFC_REAL_16_QUIET_NAN` exists, the template's `fast` bootstrap path searches for the first usable comparison seed before running the normal update loop.
- The masked worker handles `mask == NULL` by delegating to the unmasked function; otherwise it converts the mask descriptor to `LOGICAL(1)`, ignores false entries, and leaves the result zeroed if no masked element qualifies.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_REAL_16) && defined(HAVE_GFC_INTEGER_4)`.
- Depends on `libgfortran.h` and the common generated MAXLOC template.
- Optional runtime bounds checking controls whether descriptor/mask extent validation runs.

## Integration Points
- Exported via `export_proto` for libgfortran's quad-precision MAXLOC entry selection.
- Shares the common array descriptor and logical mask ABI with the rest of the runtime.

## Risks
- Precision-specific edge cases depend on target support macros such as `GFC_REAL_16_QUIET_NAN` and `GFC_REAL_16_INFINITY`.
- Generated duplication across floating-point kinds increases the blast radius of template regressions.
- Manual pointer arithmetic can fail silently in unchecked configurations if descriptors are malformed.

## Test/Build Signals
- No file-local tests are visible here.
- The `HAVE_GFC_*` guards and exported symbols are the build participation signals.
- Rank checks, optional bounds checks, and zero-result handling are the only built-in correctness indicators.
