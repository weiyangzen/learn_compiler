# Research: sources/gcc/libgfortran/generated/maxloc0_4_r17.c

## Purpose
Implements MAXLOC for `REAL(17)` arrays, returning 1-based subscripts in `INTEGER(4)`. This file exists for targets that expose the `REAL(17)` kind macros used by libgfortran's generator.

## Important APIs/Data Structures
- Entry points: `maxloc0_4_r17`, `mmaxloc0_4_r17`, `smaxloc0_4_r17`.
- Descriptors: `gfc_array_r17` source, `gfc_array_i4` result, `gfc_array_l1` array mask.
- Internal state: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, and `maxval` as `GFC_REAL_17`.
- Uses the standard descriptor/runtime helper set from `libgfortran.h`.

## Control Flow
- Checks for positive rank, allocates destination storage if absent, and returns zeros for any empty extent.
- The unmasked worker initializes the result vector to ones and manually traverses the descriptor, updating the saved location when a better value appears.
- Bootstrap uses `-GFC_REAL_17_INFINITY` or `-GFC_REAL_17_HUGE`.
- If `GFC_REAL_17_QUIET_NAN` is defined, the generated `fast` path establishes an initial comparable value before the regular comparison loop; `back` then chooses first-vs-last tie behavior.
- `mmaxloc0_4_r17` converts array masks to `LOGICAL(1)` and only evaluates masked-in elements, while `smaxloc0_4_r17` returns zeros immediately for a false scalar mask.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_REAL_17) && defined(HAVE_GFC_INTEGER_4)`.
- Depends on `libgfortran.h` and the generated MAXLOC template logic.
- Uses optional bounds helpers when runtime bounds checking is enabled.

## Integration Points
- Exported with `export_proto` for the runtime's `REAL(17)` specialization table.
- Uses the common descriptor ABI and the standard logical-mask normalization path.

## Risks
- This specialization only exists on targets with `REAL(17)` support, so it is more likely to receive less test coverage than common kinds.
- Floating-point edge behavior depends on target-specific macro availability.
- Template duplication and hand-rolled pointer arithmetic make regressions non-local and hard to audit.

## Test/Build Signals
- No direct tests are present in the file.
- Build presence is governed by the `HAVE_GFC_*` guards and the symbol exports.
- Runtime rank validation, optional shape checks, and zero-result paths are the only local correctness signals.
