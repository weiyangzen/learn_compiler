# Research: sources/gcc/libgfortran/generated/count_2_l.c

## Purpose
Provides the kind-2 integer result specialization of the `COUNT` intrinsic over logical arrays.

## Important APIs/Data Structures
- Exported symbol `count_2_l`.
- Result descriptor `gfc_array_i2`; source descriptor `gfc_array_l1`.
- Shared descriptor accessors and runtime helpers.

## Control Flow
The implementation follows the standard libgfortran reduction template: compute the result extents by removing `DIM`, allocate or validate the result array, normalize the logical source pointer, and iterate sections using manual counters. For each destination element it scans the reduced axis and increments a kind-2 accumulator for every true source element. Empty sections produce zero.

## Dependencies
- Requires `HAVE_GFC_INTEGER_2`.
- Uses descriptor and bounds-check support from `libgfortran.h`.

## Integration Points
- Used when Fortran `COUNT` returns an integer(kind=2) array.
- Receives logical source descriptors whose width is interpreted through shared descriptor-size rules.

## Risks
- Count overflow is possible for large reductions because the accumulator width matches the requested result kind.
- Any divergence from the shared reduction template could introduce inconsistent shape semantics across `COUNT` variants.

## Test/Build Signals
- Build inclusion is gated by kind-2 integer support.
- Bounds-check mode surfaces incorrect caller-provided result extents.
- Behavioral tests should validate shape reduction and exact counting over true/false patterns.
