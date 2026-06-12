# Research: sources/linux/lib/crypto/mpi/mpi-inline.h

## Purpose
`mpi-inline.h` provides inline limb add/subtract helpers used across the MPI implementation when building with GCC-compatible inline support.

## Important APIs/Data Structures
- `mpihelp_add_1()` adds one limb to a limb vector and propagates carry.
- `mpihelp_add()` adds a shorter vector into a longer vector.
- `mpihelp_sub_1()` subtracts one limb and propagates borrow.
- `mpihelp_sub()` subtracts a shorter vector from a longer vector.
- Uses `mpi_ptr_t`, `mpi_size_t`, and `mpi_limb_t` from `mpi-internal.h`.

## Control Flow
The one-limb helpers update the first limb, propagate carry or borrow until it stops, then copy the untouched tail if destination and source differ. The vector helpers first process the common-size prefix through non-inline `mpihelp_add_n()` or `mpihelp_sub_n()`, then fold the carry/borrow into the remaining high limbs.

## Dependencies
- Included by `mpi-internal.h` under `__GNUC__`.
- Depends on external limb-vector primitives declared in `mpi-internal.h`.

## Integration Points
Object-level arithmetic, multiplication, Karatsuba combination, and division correction paths all rely on these helpers for carry propagation.

## Risks
The helpers assume nonnegative sizes and the documented ordering where `s1_size >= s2_size`. Incorrect callers can underflow loop counts or miss carries.

## Test/Build Signals
Build signals are successful inlining without duplicate symbol definitions. Tests should stress carry/borrow propagation across all limbs, zero carry fast paths, and overlapping source/destination behavior.
