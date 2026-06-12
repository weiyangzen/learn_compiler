# Research: sources/linux/lib/crypto/mpi/mpi-pow.c

## Purpose
`mpi-pow.c` implements modular exponentiation, computing `res = base ^ exp mod mod`.

## Important APIs/Data Structures
- `mpi_powm()` is the exported modular exponentiation API.
- Uses temporary limb buffers for normalized modulus, reduced base, exponent copies, result alternation, and Karatsuba scratch.
- Uses `struct karatsuba_ctx` for multiplication scratch management.
- Uses `mpih_sqr_n_basecase()`, `mpih_sqr_n()`, `mpihelp_mul()`, `mpihelp_mul_karatsuba_case()`, and `mpihelp_divrem()`.

## Control Flow
The function rejects a zero modulus, handles zero exponent as `1 mod mod`, normalizes the modulus, reduces an oversized base, and then performs left-to-right square-and-multiply over exponent bits. Intermediate results alternate between result and scratch buffers to avoid extra copying, are reduced after each square/multiply, then are reduced against the original modulus. Negative bases with odd exponents are adjusted at the end.

## Dependencies
- Includes `linux/export.h`, `linux/sched.h`, `linux/string.h`, `mpi-internal.h`, and `longlong.h`.
- Calls `cond_resched()` inside the exponent loop.

## Integration Points
This is the main MPI operation needed by public-key crypto code. It shares helper routines with multiplication and division.

## Risks
The algorithm is not constant-time with respect to exponent bits. Memory allocation is extensive, and alias handling between `res`, `base`, `exp`, and `mod` is complex.

## Test/Build Signals
Build exports `mpi_powm`. Tests should cover zero exponent, zero modulus rejection, base larger than modulus, negative base with odd/even exponents, destination aliasing, and large operands crossing the Karatsuba threshold.
