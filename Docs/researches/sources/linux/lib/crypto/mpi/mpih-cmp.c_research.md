# Research: sources/linux/lib/crypto/mpi/mpih-cmp.c

## Purpose
`mpih-cmp.c` compares two equal-length limb arrays as unsigned multi-precision magnitudes.

## Important APIs/Data Structures
- `mpihelp_cmp(op1_ptr, op2_ptr, size)` returns `1`, `0`, or `-1`.
- Operands are `mpi_ptr_t` arrays with `mpi_size_t` limb count.
- Comparison starts at the most-significant limb.

## Control Flow
The function walks from `size - 1` down to zero, exits on the first differing limb, and returns the unsigned ordering. If all limbs match, it returns zero.

## Dependencies
- Includes `mpi-internal.h`.
- Assumes callers already know both operands have the same limb count.

## Integration Points
Used by object-level comparison, signed add/subtract decisions, Karatsuba split comparisons, and division quotient estimation/correction.

## Risks
The loop uses a signed size type; callers must not pass negative sizes. The implementation deliberately avoids subtracting words to prevent signed overflow in the return calculation.

## Test/Build Signals
Tests should cover equal arrays, first difference at high/middle/low limbs, all-zero arrays, and size-one comparisons.
