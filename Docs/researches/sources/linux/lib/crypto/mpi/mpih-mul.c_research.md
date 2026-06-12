# Research: sources/linux/lib/crypto/mpi/mpih-mul.c

## Purpose
`mpih-mul.c` implements low-level limb multiplication and squaring, including Karatsuba recursion for larger operands.

## Important APIs/Data Structures
- `mpihelp_mul()` is the main unequal-size multiplication helper.
- `mpihelp_mul_karatsuba_case()` handles large multiplication using reusable scratch context.
- `mpih_sqr_n_basecase()` and `mpih_sqr_n()` square equal-size limb vectors.
- `mpihelp_release_karatsuba_ctx()` frees recursive scratch buffers.
- `struct karatsuba_ctx` tracks `tspace`, `tp`, and nested contexts.

## Control Flow
Small multiplications use schoolbook loops with `mpihelp_mul_1()` and `mpihelp_addmul_1()`. Equal-size large multiplications split operands, recursively compute high, low, and middle products, then recombine. Odd sizes are handled by multiplying the even prefix and adding the top limb separately. The public helper chooses schoolbook below `KARATSUBA_THRESHOLD` and Karatsuba above it.

## Dependencies
- Includes `linux/string.h`, `mpi-internal.h`, and `longlong.h`.
- Relies on add/sub/mul single-limb helpers declared in `mpi-internal.h`.

## Integration Points
Used by `mpi_mul()` and `mpi_powm()` for core multiplication and squaring.

## Risks
Destination overlap with operands is forbidden at this layer. Scratch allocation failures must release partially allocated Karatsuba contexts to avoid leaks.

## Test/Build Signals
Tests should cover zero and one-limb multipliers, odd/even sizes, threshold transitions, squaring, unequal operand sizes, and allocation-failure cleanup paths where fault injection is available.
