# Research: sources/linux/lib/crypto/mpi/generic_mpih-add1.c

## Purpose

`generic_mpih-add1.c` implements the generic low-level MPI helper that adds one limb vector to another and returns the carry.

## Important APIs and Data Structures

- The central API is the generic `mpihelp_add_n()`-style routine defined by this source's included macro/name convention.
- Operands are arrays of `mpi_limb_t` limbs, with a limb count supplied by the caller.
- The return value is the final carry limb.

## Control Flow

The routine iterates from least-significant limb upward, adds corresponding source limbs plus carry, stores the result limb, and updates carry based on unsigned overflow. After all limbs are processed it returns the carry to the caller.

## Dependencies

The file depends on MPI internal headers for `mpi_limb_t`, limb counts, and helper attributes/macros. It is compiled into `mpi.o` through `mpi/Makefile` when `CONFIG_MPILIB` is enabled.

## Integration Points

Higher-level MPI addition and multi-precision arithmetic call this helper for same-length vector addition. It can be replaced by architecture-specific assembly in other configurations, so its ABI must match the MPI core expectation.

## Risks

Carry propagation must be exact for all limb widths. Source and destination aliasing rules must match caller expectations. Off-by-one iteration bugs corrupt large integers and can affect cryptographic verification paths using MPI.

## Test and Build Signals

Build signals include successful linkage into `mpi.o` with no duplicate add helper. Runtime signals include MPI addition tests covering zero carry, final carry, maximum-limb overflow, and in-place destination cases if supported.
