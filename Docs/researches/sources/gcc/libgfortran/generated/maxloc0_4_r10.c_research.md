# Research: sources/gcc/libgfortran/generated/maxloc0_4_r10.c

## Purpose
Implements MAXLOC for `REAL(10)` arrays with subscript results stored in `INTEGER(4)`. It is one floating-point specialization in libgfortran's generated MAXLOC set.

## Important APIs/Data Structures
- Entry points: `maxloc0_4_r10`, `mmaxloc0_4_r10`, `smaxloc0_4_r10`.
- Descriptors: `gfc_array_r10` source, `gfc_array_i4` result, `gfc_array_l1` array mask.
- State: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, and `maxval` of type `GFC_REAL_10`.
- Helper API: descriptor accessors, `xmallocarray`, `runtime_error`, bounds helpers, and `GFOR_POINTER_TO_L1`.

## Control Flow
- Validates rank, allocates the result vector if needed, and returns zeros on empty extents.
- The unmasked worker initializes destination coordinates to one and walks the descriptor manually.
- Floating-point bootstrap starts from `-GFC_REAL_10_INFINITY` or `-GFC_REAL_10_HUGE`.
- When `GFC_REAL_10_QUIET_NAN` is defined, the template uses a `fast` flag to find the first comparable element before entering the steady-state update loop; afterwards `back` controls whether ties keep the first or last maximum.
- `mmaxloc0_4_r10` normalizes logical masks to `LOGICAL(1)` and only updates from masked-in elements; `smaxloc0_4_r10` converts a false scalar mask into an all-zero result without scanning.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_REAL_10) && defined(HAVE_GFC_INTEGER_4)`.
- Depends on `libgfortran.h` and the generated MAXLOC template.
- Uses runtime bounds helpers only when bounds checking is enabled.

## Integration Points
- Exported through `export_proto` for the runtime's `REAL(10)` MAXLOC dispatch.
- Shares the standard array descriptor ABI and mask conversion path used by other intrinsic workers.

## Risks
- Floating-point edge cases depend on the generated `QUIET_NAN` bootstrap path and target macro availability.
- The explicit multidimensional iteration is duplicated across files and can regress broadly if the template changes.
- With bounds checking disabled, malformed descriptors can misdirect pointer arithmetic.

## Test/Build Signals
- No embedded tests or build scripts are present.
- The `HAVE_GFC_*` guard pair and exported symbols are the build-time presence signals.
- Runtime self-checks are limited to rank validation, optional shape checks, and explicit zero-result paths.
