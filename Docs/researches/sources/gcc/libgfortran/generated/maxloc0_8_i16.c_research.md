# Research: sources/gcc/libgfortran/generated/maxloc0_8_i16.c

## Purpose
Implements MAXLOC for `INTEGER(16)` arrays with the result coordinate vector stored in `INTEGER(8)`. It is the wide-data, 64-bit-result signed specialization in this work item.

## Important APIs/Data Structures
- Entry points: `maxloc0_8_i16`, `mmaxloc0_8_i16`, `smaxloc0_8_i16`.
- Descriptors: `gfc_array_i16` source, `gfc_array_i8` result, `gfc_array_l1` mask.
- Core state: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, `maxval` as `GFC_INTEGER_16`.
- Helper API: descriptor macros, `xmallocarray`, `runtime_error`, bounds helpers, and `GFOR_POINTER_TO_L1`.

## Control Flow
- Checks rank, lazily allocates the destination descriptor, and returns zeros for any empty extent.
- Initializes the unmasked destination vector to one-based coordinates and scans using explicit per-dimension counter rollback.
- `back` chooses whether equal maxima overwrite the stored location.
- `maxval` starts from `-GFC_INTEGER_16_INFINITY` or `(-GFC_INTEGER_16_HUGE-1)`.
- `mmaxloc0_8_i16` delegates to the unmasked scan when no array mask is provided, otherwise normalizes the mask to `LOGICAL(1)`, ignores false positions, and keeps the destination zeroed if no masked element qualifies; the scalar-mask worker simply selects between full scan and zero result.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_INTEGER_16) && defined(HAVE_GFC_INTEGER_8)`.
- Depends on `libgfortran.h` and the generated MAXLOC template include set.
- Inherits the template's optional `QUIET_NAN` bootstrap branch.

## Integration Points
- Exported with `export_proto` for the runtime's `INTEGER(16) -> INTEGER(8)` MAXLOC specialization.
- Uses the shared descriptor ABI and standard logical mask conversion path.

## Risks
- The specialization mixes 128-bit data with 64-bit result coordinates, which is deliberate ABI behavior but easy to misread.
- Generated counter/stride logic is fragile and replicated across many files.
- Without bounds checking, descriptor mistakes can misdirect pointer traversal.

## Test/Build Signals
- No file-local tests are present.
- Build-time presence is indicated by the `HAVE_GFC_*` guard pair and exported symbols.
- Rank checks, optional bounds/mask extent checks, and explicit zero-result behavior are the only embedded correctness signals.
