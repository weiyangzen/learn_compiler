# Research: sources/linux/lib/crypto/mpi/generic_mpih-mul1.c

## Purpose

`generic_mpih-mul1.c` implements the generic MPI helper that multiplies a limb vector by a single limb and returns the carry.

## Important APIs and Data Structures

- The central API is the generic `mpihelp_mul_1()`-style routine.
- It consumes a source `mpi_limb_t` vector, a single multiplier limb, and a limb count.
- It writes a destination vector and returns the high carry limb.

## Control Flow

The routine iterates from least-significant limb upward, computes a double-width product of the current source limb and multiplier plus carry, stores the low limb, and carries the high limb into the next iteration.

## Dependencies

The file depends on MPI internal headers for limb types and double-limb multiplication macros or typedefs. It is built as part of `mpi.o` when `CONFIG_MPILIB` is enabled.

## Integration Points

Higher-level MPI multiplication and scaling routines use this primitive for schoolbook multiplication and multiply-by-small operations.

## Risks

Double-width multiplication must be implemented correctly for the target limb size. Carry propagation and destination aliasing rules are critical. A multiplier of zero or one should still follow the same ABI and return correct carry.

## Test and Build Signals

Runtime signals include vector-by-limb multiplication tests with zero, one, maximum limbs, and final carry cases. Build signals include successful linkage of MPI multiplication helpers.
