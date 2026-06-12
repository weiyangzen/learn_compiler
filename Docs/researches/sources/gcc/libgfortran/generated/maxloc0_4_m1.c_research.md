# Research: sources/gcc/libgfortran/generated/maxloc0_4_m1.c

## Purpose
Implements MAXLOC for unsigned `INTEGER(1)` storage (`gfc_array_m1`) with result subscripts returned as `INTEGER(4)`. It covers unmasked, descriptor-masked, and scalar-masked entrypoints for this unsigned specialization.

## Important APIs/Data Structures
- Entry points: `maxloc0_4_m1`, `mmaxloc0_4_m1`, `smaxloc0_4_m1`.
- Descriptors: `gfc_array_m1` source, `gfc_array_i4` result, `gfc_array_l1` mask.
- State: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, and `maxval` as `GFC_UINTEGER_1`.
- Runtime helpers: descriptor accessors, `xmallocarray`, `runtime_error`, bounds helpers, and `GFOR_POINTER_TO_L1`.

## Control Flow
- Validates rank, allocates destination storage when needed, and returns zeros for any empty dimension.
- The unmasked path initializes result positions to one, then iterates with explicit counters and stride rollback logic.
- `back` controls whether equal maxima keep the first occurrence or replace it with the last occurrence.
- For unsigned data, `maxval` falls back to `0` when no `GFC_UINTEGER_1_INFINITY` macro exists, so the first element at or above zero establishes the initial winner.
- `mmaxloc0_4_m1` handles `mask == NULL` by reusing the unmasked worker; otherwise it normalizes the mask descriptor to `LOGICAL(1)`, leaves the destination at zero until a masked-in element is accepted, and skips false mask positions.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_UINTEGER_1) && defined(HAVE_GFC_INTEGER_4)`.
- Depends on `libgfortran.h` and the generated template include set.
- The template still carries an optional `QUIET_NAN` bootstrap branch even though the source kind is unsigned integer.

## Integration Points
- Published via `export_proto` for libgfortran's MAXLOC dispatch.
- Uses the common descriptor ABI and standard logical-mask conversion path.

## Risks
- Using `0` as the fallback floor is correct for unsigned data but makes the bootstrap behavior differ from signed and real specializations.
- Manual descriptor walking is easy to misuse if extents or strides are inconsistent.
- Generated duplication makes template maintenance the real correctness bottleneck.

## Test/Build Signals
- No dedicated tests are defined here.
- The `HAVE_GFC_*` guards and exported symbols are the observable build signals.
- Runtime rank checks, optional shape validation, and zero-result handling for empty or fully masked-out scans are the local correctness mechanisms.
