# Research: sources/linux/lib/crypto/mpi/generic_mpih-mul3.c

## Purpose

`generic_mpih-mul3.c` implements a generic MPI multiply-subtract helper variant used by division or reduction-style arithmetic.

## Important APIs and Data Structures

- The central API is the generic `mpihelp_submul_1()`-style routine.
- It multiplies a source limb vector by a single limb, subtracts the products from a destination vector, and returns the borrow/carry-out value.
- Operands are `mpi_limb_t` arrays plus a limb count and multiplier limb.

## Control Flow

The helper scans limbs from low to high, computes the product plus incoming carry/borrow, subtracts the low part from the destination limb, stores the result, and propagates both product high bits and subtraction borrow into the next iteration.

## Dependencies

It depends on MPI internal headers for limb arithmetic and double-width product support, and on `mpi/Makefile` for inclusion in `mpi.o`.

## Integration Points

MPI division, modular reduction, and large-number arithmetic can use this primitive to subtract estimated multiples from a working remainder.

## Risks

Borrow accounting is subtle because product carry and subtraction borrow interact. Off-by-one returned borrow values can break quotient correction in division. Destination overlap and valid limb count assumptions must match MPI core callers.

## Test and Build Signals

Runtime signals include subtract-multiply tests where no borrow occurs, long borrow chains occur, and quotient-correction style cases hit maximum limbs. Build signal is successful MPI linkage.
