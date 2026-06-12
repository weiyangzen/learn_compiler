# Research: sources/gcc/libgfortran/generated/maxloc0_4_i4.c

## Purpose
Implements MAXLOC for `INTEGER(4)` arrays with `INTEGER(4)` result subscripts. This is the self-kind specialization used when both the data elements and the returned coordinates use 32-bit integer storage.

## Important APIs/Data Structures
- Entry points: `maxloc0_4_i4`, `mmaxloc0_4_i4`, `smaxloc0_4_i4`.
- Descriptors: `gfc_array_i4` for both source and result, plus `gfc_array_l1` for array masks.
- Internal state: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, and `maxval` as `GFC_INTEGER_4`.
- Runtime surface: descriptor macros, `xmallocarray`, `runtime_error`, bounds helpers, and `GFOR_POINTER_TO_L1`.

## Control Flow
- Validates rank, allocates result storage on demand, and returns a zero vector if any extent is empty.
- The unmasked worker initializes the result to ones, then scans manually across dimensions using stride arithmetic and updates the saved location when a better value is found.
- `back` flips tie resolution from strict-greater to greater-or-equal, matching Fortran's BACK argument semantics.
- `maxval` starts from `-GFC_INTEGER_4_INFINITY` when available or `(-GFC_INTEGER_4_HUGE-1)` otherwise.
- `mmaxloc0_4_i4` handles descriptor masks by normalizing them to `LOGICAL(1)` and only comparing masked-in elements; `smaxloc0_4_i4` short-circuits false scalar masks to zero output.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_INTEGER_4) && defined(HAVE_GFC_INTEGER_4)`.
- Depends on `libgfortran.h` and the standard generated MAXLOC template.
- Carries the template's optional `QUIET_NAN` bootstrap logic.

## Integration Points
- `export_proto` exposes the specialization to libgfortran's MAXLOC entrypoint selection.
- Interacts with the shared descriptor ABI, so correctness depends on valid strides, extents, and destination layout.

## Risks
- The guard condition is mechanically generated and shows the template's duplication directly, which can obscure subtle specialization differences.
- Manual counter rollback is not self-describing and is easy to break during template maintenance.
- Optional bounds checking means some misuse only fails in checked runtime configurations.

## Test/Build Signals
- No file-local tests are present.
- Presence of the exported symbol trio under the `HAVE_GFC_*` guard is the build indicator.
- Runtime rank validation, optional shape checks, and zero-result fallbacks are the only embedded correctness signals.
