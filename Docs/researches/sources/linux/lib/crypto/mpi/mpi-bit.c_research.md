# Research: sources/linux/lib/crypto/mpi/mpi-bit.c

## Purpose
`mpi-bit.c` provides bit-level utilities for MPI normalization, bit-length calculation, bit testing/setting, and right shifts.

## Important APIs/Data Structures
- `mpi_normalize()` trims zero most-significant limbs.
- `mpi_get_nbits()` returns the exact bit length of an MPI magnitude.
- `mpi_test_bit()` and `mpi_set_bit()` access individual bits.
- `mpi_rshift()` right-shifts an MPI in place or into another MPI.
- Uses `mpi_limb_t`, `BITS_PER_MPI_LIMB`, and limb shift helper `mpihelp_rshift()`.

## Control Flow
The bit-length path normalizes first, then counts leading zeros in the top limb. `mpi_set_bit()` grows storage when the requested limb is not present and zero-fills spare allocated limbs. `mpi_rshift()` has separate in-place, whole-limb, and sub-limb-copy paths, then normalizes the result.

## Dependencies
- Includes `linux/export.h`, `mpi-internal.h`, and `longlong.h`.
- Uses `count_leading_zeros()` and MPI allocation helpers.

## Integration Points
These exported helpers are used by MPI consumers that need key-size checks, exponent bit traversal, or shift operations. `mpi_get_nbits()` also supports external encoders.

## Risks
`mpi_set_bit()` must preserve zeroed intermediate limbs after resize. `mpihelp_rshift()` is not called with a zero-bit shift; the file explicitly copies instead for that case.

## Test/Build Signals
Build exports `mpi_get_nbits`, `mpi_test_bit`, `mpi_set_bit`, and `mpi_rshift`. Tests should cover shifts by zero, by whole limbs, beyond the value size, in-place shifts, and setting sparse high bits.
