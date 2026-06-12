# Research: sources/linux/lib/crypto/mpi/generic_mpih-mul2.c

## Purpose

`generic_mpih-mul2.c` implements a generic MPI multiply-add helper variant used by schoolbook multi-limb multiplication.

## Important APIs and Data Structures

- The central API is the generic `mpihelp_addmul_1()`-style routine.
- It multiplies a source limb vector by one limb, adds the products into an existing destination vector, and returns the carry.
- Operands are `mpi_limb_t` arrays and a limb count.

## Control Flow

For each limb, the helper computes `src[i] * multiplier + dst[i] + carry`, stores the low result back to the destination, and propagates the high carry. At the end it returns the final carry for the caller to store in the next limb.

## Dependencies

The file depends on MPI internal limb arithmetic macros and is included in the MPI composite object by `mpi/Makefile`.

## Integration Points

The MPI multiplication core uses this helper to accumulate one partial product row into an existing result buffer. It must match the ABI expected by generic and any architecture-specific MPI code.

## Risks

The addition of the existing destination limb creates two carry sources: product high bits and addition overflow. Mishandling either corrupts multiplication results. In-place destination behavior must match caller assumptions.

## Test and Build Signals

Runtime signals include multiply-add tests with destination overflow, maximum multiplier, zero multiplier, and multi-limb carry chains. Build signal is successful inclusion in `mpi.o`.
