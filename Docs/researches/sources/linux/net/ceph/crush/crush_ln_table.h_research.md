# Research: sources/linux/net/ceph/crush/crush_ln_table.h

## Purpose
Provides fixed-point lookup tables used by CRUSH straw2 selection to approximate logarithms deterministically without floating point.

## Important APIs and Data Structures
Defines static arrays `__RH_LH_tbl` and `__LL_tbl`. Comments document the scaling: reciprocal and log2 components are precomputed around powers of two for use by `crush_ln()` in `mapper.c`.

## Control Flow
The header has no functions. `mapper.c` includes it and indexes the tables while computing `2^44 * log2(input + 1)` for straw2 draw calculations.

## Dependencies
Uses kernel or compat integer types depending on build context. Guarded by `CEPH_CRUSH_LN_H`.

## Integration Points
Included only by the CRUSH mapper. It is part of the deterministic placement algorithm: table values directly influence straw2 bucket choice and therefore OSD placement.

## Risks
Any table value change can remap data placement across the cluster. Signedness and width are important because mapper arithmetic uses 64-bit fixed-point shifts. The arrays are static in the including translation unit, so duplicate inclusion is avoided by the guard.

## Test/Build Signals
Builds through `crush/mapper.o`. Test signals are CRUSH straw2 placement vectors compared with known user-space Ceph results and cross-architecture consistency checks.
