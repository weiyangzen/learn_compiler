# Research: sources/gcc/libgfortran/generated/maxloc0_4_r8.c

## Purpose
Implements MAXLOC for `REAL(8)` arrays with returned subscripts stored in `INTEGER(4)`. It is the double-precision member of the 32-bit result specialization set.

## Important APIs/Data Structures
- Entry points: `maxloc0_4_r8`, `mmaxloc0_4_r8`, `smaxloc0_4_r8`.
- Descriptors: `gfc_array_r8` source, `gfc_array_i4` result, `gfc_array_l1` array mask.
- Internal state: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, `maxval` as `GFC_REAL_8`.
- Uses descriptor/runtime helpers from `libgfortran.h` for traversal, allocation, bounds checking, and mask conversion.

## Control Flow
- Rejects rank-0 arrays, allocates the result vector on demand, and returns zeros if any dimension is empty.
- Initializes the unmasked result to one-based coordinates and iterates the descriptor manually.
- Floating-point bootstrap uses `-GFC_REAL_8_INFINITY` or `-GFC_REAL_8_HUGE`.
- If quiet NaN support macros are available, the generated `fast` startup path seeds `maxval` before the regular comparison loop; `back` controls last-vs-first tie updates.
- The masked worker converts array masks to `LOGICAL(1)`, ignores false entries, and keeps an all-zero result when the mask never selects a candidate; the scalar-mask worker only chooses between the unmasked scan and that zero path.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_REAL_8) && defined(HAVE_GFC_INTEGER_4)`.
- Depends on `libgfortran.h` and the generated MAXLOC template machinery.
- Uses optional runtime bounds helpers when bounds checking is enabled.

## Integration Points
- Exported via `export_proto` for double-precision MAXLOC dispatch inside libgfortran.
- Shares the same descriptor ABI and logical-mask normalization helper as the other specializations.

## Risks
- Floating-point corner cases are macro-driven and may vary slightly across targets.
- The manual multidimensional iteration is dense generated code and not easy to inspect for regressions.
- Unchecked descriptor misuse can cause invalid pointer stepping.

## Test/Build Signals
- No explicit tests are embedded.
- Build visibility is determined by the `HAVE_GFC_*` guard pair and symbol exports.
- Rank validation, optional shape checks, and zero-result behavior are the file's only built-in correctness signals.
