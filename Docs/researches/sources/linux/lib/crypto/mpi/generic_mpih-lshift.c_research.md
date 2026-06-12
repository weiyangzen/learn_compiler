# Research: sources/linux/lib/crypto/mpi/generic_mpih-lshift.c

## Purpose

`generic_mpih-lshift.c` implements the generic MPI limb-vector left-shift helper and returns the bits shifted out of the high end.

## Important APIs and Data Structures

- The central API is the generic `mpihelp_lshift()`-style routine used by MPI internals.
- Inputs are source and destination `mpi_limb_t` arrays, a limb count, and a shift count smaller than one limb.
- The return value contains high bits carried out by the shift.

## Control Flow

The helper walks limbs in an order that preserves data for supported overlap, combines each source limb shifted left with carry bits from the next lower limb, stores the destination limb, and computes the final high carry from the most-significant source limb.

## Dependencies

The file depends on MPI internal limb types, limb bit-width macros, and Kbuild inclusion from `mpi/Makefile`.

## Integration Points

MPI normalization, multiplication, division, and bit-shift APIs use this primitive when moving multi-limb integers by non-limb-aligned bit counts.

## Risks

The shift count must be in the valid range expected by MPI callers; shifting by a full limb width is undefined in C. Overlap direction is important for in-place shifts. Incorrect returned carry breaks callers that append a new high limb after shifting.

## Test and Build Signals

Runtime signals include MPI left-shift tests for shifts of 1, limb_bits - 1, zero high carry, nonzero high carry, and overlapping source/destination buffers. Build signal is inclusion in `mpi.o` under `CONFIG_MPILIB`.
