# Research: sources/linux/lib/crypto/mpi/mpih-div.c

## Purpose
`mpih-div.c` implements low-level limb division and modulo helpers used by object-level MPI division and modular arithmetic.

## Important APIs/Data Structures
- `mpihelp_mod_1()` returns the remainder of a limb vector divided by one limb.
- `mpihelp_divrem()` divides multi-limb numerator by multi-limb denominator and writes quotient/remainder in caller-provided limb storage.
- `mpihelp_divmod_1()` writes a single-limb-divisor quotient and returns the remainder.
- Uses `UDIV_QRNND_PREINV()`, `udiv_qrnnd()`, `umul_ppmm()`, `add_ssaaaa()`, and `sub_ddmmss()`.

## Control Flow
Single-limb helpers choose between direct division and pre-inverted division based on `UDIV_TIME` versus `UMUL_TIME`. `mpihelp_divrem()` has separate cases for divisor sizes zero, one, two, and larger. The general case estimates quotient limbs from the top denominator limbs, subtracts `q * divisor`, and corrects overestimates by adding the divisor back.

## Dependencies
- Includes `mpi-internal.h` and `longlong.h`.
- Requires normalized divisors for `mpihelp_divrem()` except where callers use single-limb helpers.

## Integration Points
Called by `mpi-div.c`, `mpi-pow.c`, and modular multiply paths. It is the central implementation for remainder reduction after multiplication and exponentiation.

## Risks
The `dsize == 0` case intentionally triggers division by zero if reached, relying on callers to prevent it. Quotient and numerator overlap constraints are strict and documented in comments.

## Test/Build Signals
Tests should cover one-limb, two-limb, and larger divisors; normalized and normalization-required single-limb divisors; quotient extra limbs; quotient overestimate correction; and in-place remainder storage.
