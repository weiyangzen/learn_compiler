# Research: sources/linux/lib/crypto/mpi/generic_mpih-rshift.c

## Purpose

`generic_mpih-rshift.c` implements the generic MPI limb-vector right-shift helper and returns the bits shifted out of the low end.

## Important APIs and Data Structures

- The central API is the generic `mpihelp_rshift()`-style routine.
- Inputs are source and destination `mpi_limb_t` arrays, a limb count, and a shift count smaller than one limb.
- The return value contains low bits discarded by the shift.

## Control Flow

The helper walks the source limbs in the direction needed for overlap safety, combines each limb shifted right with carry bits from the next higher limb, writes destination limbs, and returns the low-order bits shifted out of the original least-significant limb.

## Dependencies

The file depends on MPI internal limb types and limb bit-count macros, and is built through `mpi/Makefile` under `CONFIG_MPILIB`.

## Integration Points

MPI normalization, division, modular arithmetic, and public right-shift operations use this primitive for bit shifts that are not whole-limb moves.

## Risks

Shift counts must avoid undefined full-width shifts. Overlap direction matters for in-place right shifts. The returned discarded bits are often used by callers for rounding or normalization decisions, so they must be exact.

## Test and Build Signals

Runtime signals include right-shift tests for shift 1, limb_bits - 1, discarded low bits, high carry-in between limbs, and overlapping buffers. Build signal is successful inclusion in `mpi.o`.
