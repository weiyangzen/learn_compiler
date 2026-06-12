# Research: sources/gcc/libgfortran/generated/maxloc0_4_r4.c

## Purpose
Implements MAXLOC for `REAL(4)` arrays with `INTEGER(4)` subscripts. This is the common single-precision floating-point specialization in libgfortran's generated MAXLOC family.

## Important APIs/Data Structures
- Entry points: `maxloc0_4_r4`, `mmaxloc0_4_r4`, `smaxloc0_4_r4`.
- Descriptors: `gfc_array_r4` source, `gfc_array_i4` result, `gfc_array_l1` mask.
- Working state: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, and `maxval` as `GFC_REAL_4`.
- Runtime helpers include descriptor accessors, `xmallocarray`, `runtime_error`, bounds helpers, and `GFOR_POINTER_TO_L1`.

## Control Flow
- Validates rank, allocates destination storage on demand, and returns zeros if any extent is empty.
- The unmasked path initializes destination coordinates to one and scans the descriptor manually with explicit counter reset logic.
- Comparison bootstrap uses `-GFC_REAL_4_INFINITY` or `-GFC_REAL_4_HUGE`.
- The `QUIET_NAN`-guarded `fast` path is meaningful here: it finds an initial comparable element before the normal update loop, then `back` controls whether equal maxima overwrite the previous winner.
- `mmaxloc0_4_r4` handles array masks by normalizing them to `LOGICAL(1)` and only considering true entries; `smaxloc0_4_r4` writes zeros without scanning when the scalar mask is false.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_REAL_4) && defined(HAVE_GFC_INTEGER_4)`.
- Depends on `libgfortran.h` and the shared generated MAXLOC template.
- Bounds and mask extent validation only run when `compile_options.bounds_check` is active.

## Integration Points
- Published with `export_proto` for the runtime's single-precision MAXLOC dispatch.
- Relies on the standard array descriptor ABI and shared logical mask conversion helper.

## Risks
- NaN handling depends on target macro definitions and the generated bootstrap logic.
- The explicit multidimensional traversal is repetitive template code, so maintenance errors can affect many files at once.
- Descriptor misuse in unchecked builds can produce subtle wrong answers rather than immediate failures.

## Test/Build Signals
- No direct tests are defined inside the source.
- Build inclusion is driven by the `HAVE_GFC_*` guard pair and exported symbols.
- Runtime rank checks, optional shape checks, and explicit zero-result handling are the local correctness signals.
