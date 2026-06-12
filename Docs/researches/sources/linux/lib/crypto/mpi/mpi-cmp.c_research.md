# Research: sources/linux/lib/crypto/mpi/mpi-cmp.c

## Purpose
`mpi-cmp.c` implements signed comparisons between an MPI and an unsigned long, and between two MPIs.

## Important APIs/Data Structures
- `mpi_cmp_ui(MPI u, unsigned long v)` compares an MPI to one machine-word unsigned value.
- `mpi_cmp(MPI u, MPI v)` compares two MPIs with sign handling.
- Uses `mpi_normalize()` to remove leading zero limbs before comparing.
- Uses `mpihelp_cmp()` for same-size limb magnitude comparison.

## Control Flow
Both exported functions normalize inputs first. `mpi_cmp_ui()` handles zero, negative MPI values, multi-limb positive values, and single-limb equality/order. `mpi_cmp()` first resolves sign differences, then size differences, then calls the limb comparator and flips the result for negative operands.

## Dependencies
- Includes `linux/export.h` and `mpi-internal.h`.
- Depends on the internal representation where `sign` marks negative values and `nlimbs == 0` represents zero.

## Integration Points
Comparison results drive arithmetic branch decisions throughout the MPI implementation and are exported for external MPI callers.

## Risks
`mpi_cmp_ui()` casts `unsigned long` into one `mpi_limb_t`, so it assumes the limb type can represent the public word argument on supported configurations. Correct zero normalization is important to avoid signed negative zero behavior.

## Test/Build Signals
Build exports `mpi_cmp_ui` and `mpi_cmp`. Tests should cover positive/negative values, zero, equal magnitudes with different signs, differing limb counts, and single-limb unsigned comparisons.
