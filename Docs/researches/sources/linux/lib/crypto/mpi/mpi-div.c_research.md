# Research: sources/linux/lib/crypto/mpi/mpi-div.c

## Purpose
`mpi-div.c` implements object-level MPI division and remainder operations, including truncated division and floored modular remainder.

## Important APIs/Data Structures
- `mpi_fdiv_r()` computes a floor-style remainder suitable for modular arithmetic.
- `mpi_tdiv_r()` computes a truncated remainder by delegating to `mpi_tdiv_qr()`.
- `mpi_tdiv_qr()` computes quotient and remainder, with optional quotient output.
- Uses `mpihelp_divmod_1()`, `mpihelp_mod_1()`, `mpihelp_divrem()`, and limb shifts.

## Control Flow
`mpi_tdiv_qr()` resizes remainder and quotient, handles numerator smaller than denominator, optimizes single-limb denominators, then normalizes multi-limb denominators before calling `mpihelp_divrem()`. It restores the remainder by right-shifting after normalized division. `mpi_fdiv_r()` adjusts a nonzero truncated remainder by adding the divisor when signs require a floor remainder.

## Dependencies
- Includes `mpi-internal.h` and `longlong.h`.
- Depends on temporary limb allocation for normalized divisors and alias-safe numerator copies.

## Integration Points
`mpi_mod()` delegates to `mpi_fdiv_r()`, while modular multiply and exponentiation use truncated reduction paths directly.

## Risks
Division by an MPI with zero limbs is not explicitly rejected here before helper calls. Aliasing between quotient, remainder, numerator, and denominator requires the temporary-marker logic to remain correct.

## Test/Build Signals
Tests should cover single-limb and multi-limb divisors, exact division, negative dividends/divisors, quotient omitted, operand aliasing, and division where normalization adds an extra numerator limb.
