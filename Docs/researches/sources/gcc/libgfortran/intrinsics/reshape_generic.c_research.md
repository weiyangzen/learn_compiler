# Research: sources/gcc/libgfortran/intrinsics/reshape_generic.c

## Purpose
Implements the generic `RESHAPE` intrinsic for arbitrary array element types, including support for `PAD`, `ORDER`, descriptor allocation, and character element widths.

## Important APIs and Data Structures
- `shape_type`: rank-1 descriptor for the `SHAPE` and `ORDER` vectors.
- `parray`: generic array descriptor alias for source, pad, and result arrays.
- `reshape_internal(...)`: shared engine used by all exported entry points.
- `reshape(...)`, `reshape_char(...)`, `reshape_char4(...)`: wrappers selecting the correct element byte size.
- `reshape_packed(...)`: optimized helper used when result, source, and pad are all contiguous.

## Control Flow
`reshape_internal` reads the target rank from `SHAPE`, normalizes nonpositive extents to zero, and optionally allocates the result descriptor/data when the caller left `base_addr` null. Under bounds checking it validates result extents, verifies that `SOURCE` plus `PAD` can cover the requested shape, and checks that `ORDER` is a valid permutation. It then computes logical extents/strides for result, source, and pad. If all participating arrays are contiguous, it hands off to `reshape_packed`; otherwise it walks destination coordinates manually, copying from source until exhausted and then cycling through pad elements.

## Dependencies
- `libgfortran.h` for descriptors, allocation helpers, assertions, and `compile_options.bounds_check`.
- `string.h` for `memcpy`.
- `reshape_packed` from the companion file.

## Integration Points
This runtime is the fallback for frontend lowering of `RESHAPE`. Character wrappers pass explicit element sizes because descriptor element size alone is insufficient for `CHARACTER(KIND=4)`. The implementation also assumes frontend-populated result descriptors are either absent or already structurally compatible.

## Risks
- Manual coordinate iteration is complex and sensitive to off-by-one mistakes in stride arithmetic.
- Nonpositive values in `SHAPE` silently collapse extents to zero, which is legal but easy to misread when debugging.
- The packed fast path bypasses the general iterator, so regressions can appear only on noncontiguous descriptors or only on contiguous ones.
- When both source and pad are empty, the code calls `abort()`, treating that situation as impossible after earlier validation.

## Test/Build Signals
Strong signals include bounds-check-only errors for invalid `ORDER`, empty-shape allocation behavior, packed vs. unpacked execution, and character reshapes where byte counts differ from logical lengths. The separate exports for plain, `CHARACTER`, and `CHARACTER(KIND=4)` show this file is part of the stable runtime surface.
