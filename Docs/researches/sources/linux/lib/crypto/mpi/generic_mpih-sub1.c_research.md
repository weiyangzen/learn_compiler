# Research: sources/linux/lib/crypto/mpi/generic_mpih-sub1.c

## Purpose

`generic_mpih-sub1.c` implements the generic low-level MPI helper that subtracts one limb vector from another and returns the borrow.

## Important APIs and Data Structures

- The central API is the generic `mpihelp_sub_n()`-style routine.
- Operands are same-length `mpi_limb_t` arrays and a limb count.
- The return value is the final borrow limb.

## Control Flow

The routine iterates from least-significant limb upward, subtracts the source limb and incoming borrow from the destination/source minuend limb, stores the result, and updates borrow based on unsigned underflow. After processing all limbs it returns the final borrow.

## Dependencies

The file depends on MPI internal headers for limb types and helper declarations, and on `mpi/Makefile` to be linked into the MPI composite object.

## Integration Points

MPI subtraction, comparison-adjustment, division, and modular arithmetic call this helper for fixed-length vector subtraction. Architecture-specific implementations must keep the same ABI.

## Risks

Borrow propagation must handle long chains of zero limbs correctly. Aliasing rules with destination equal to an input must match the caller contract. Returning the wrong final borrow can make higher-level sign or normalization logic incorrect.

## Test and Build Signals

Runtime signals include subtraction tests for no borrow, final borrow, all-zero minuend, maximum limbs, and in-place operation if supported. Build signal is successful MPI linkage under `CONFIG_MPILIB`.
