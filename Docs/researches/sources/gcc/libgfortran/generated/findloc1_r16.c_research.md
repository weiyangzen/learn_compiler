# Research: sources/gcc/libgfortran/generated/findloc1_r16.c

## Purpose
Provides the `REAL(16)` specialization of rank-reducing `FINDLOC`. It searches each slice along a chosen dimension and returns a reduced-rank array of match positions.

## Important APIs/Data Structures
- `findloc1_r16`, `mfindloc1_r16`, `sfindloc1_r16`.
- `gfc_array_r16` source descriptor and `gfc_array_index_type` destination descriptor.
- `gfc_array_l1` mask descriptor, interpreted through `GFOR_POINTER_TO_L1`.
- Generic descriptor helpers and runtime diagnostics from `libgfortran.h`.

## Control Flow
The unmasked routine validates the dimension, computes source length/stride for the searched axis, and constructs stride tables for traversing the remaining coordinates. It then allocates or checks the result descriptor and runs a nested-slice traversal encoded as a single loop plus `count[]`. For each slice it does a linear equality search with optional reverse order via `back`, writing a 1-based index or `0`.

The masked variant advances both data and logical-mask cursors together and only considers elements whose mask value is true. The scalar-mask variant is split: true delegates to the unmasked routine, false performs only result shaping and zero-fill.

## Dependencies
Requires `libgfortran.h`, `<assert.h>`, and `HAVE_GFC_REAL_16`. It depends on shared runtime allocation, descriptor, and bounds-check logic.

## Integration Points
This file integrates with the generated intrinsic dispatch for `REAL(16)` Fortran arrays. Its API shape matches the other `findloc1_*` implementations, making it a kind-specific ABI leaf beneath common front-end lowering rules.

## Risks
Exact equality on quad precision is semantically strict and may not match user expectations for approximate numeric comparisons. Platform support for `REAL(16)` is also variable, so this code can disappear entirely under its compile guard. The dense generated pointer arithmetic remains a maintenance risk.

## Test/Build Signals
Compilation is conditional on `HAVE_GFC_REAL_16`. Runtime shape checks via `bounds_ifunction_return` are present, and symbol export macros indicate this file contributes callable runtime ABI entry points.
