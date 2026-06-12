# Research: sources/linux/lib/crypto/mpi/mpi-add.c

## Purpose
`mpi-add.c` implements signed MPI addition, subtraction, and modular add/subtract operations on `MPI` objects.

## Important APIs/Data Structures
- `mpi_add(w, u, v)` adds two MPIs, handling sign and aliasing.
- `mpi_sub(w, u, v)` negates a copy of `v` and reuses `mpi_add()`.
- `mpi_addm()` and `mpi_subm()` reduce the result modulo `m`.
- Uses `MPI` fields `d`, `nlimbs`, `alloced`, and `sign`.
- Uses limb helpers `mpihelp_add()`, `mpihelp_sub()`, `mpihelp_sub_n()`, and `mpihelp_cmp()`.

## Control Flow
`mpi_add()` first orders operands so `u` has at least as many limbs as `v`, resizes the destination, then branches on zero-sized `v`, differing signs, or matching signs. Differing signs subtract magnitudes and choose the sign from the larger magnitude. Matching signs add magnitudes and append a carry limb.

## Dependencies
- Includes `linux/export.h` and `mpi-internal.h`.
- Relies on allocation via `RESIZE_IF_NEEDED()` and normalization via `MPN_NORMALIZE()`.

## Integration Points
Exported GPL symbols are used by higher-level public MPI users and by local files such as `mpi-div.c`, `mpi-mod.c`, and `mpi-pow.c`.

## Risks
`mpi_sub()` allocates a full copy of `v`, so allocation failure is observable. Correctness depends on reading operand pointers after destination resize because `w` may alias either input.

## Test/Build Signals
Build should export `mpi_add`, `mpi_sub`, `mpi_addm`, and `mpi_subm`. Tests should cover signed operands, zero operands, aliasing with destination, carry growth, magnitude cancellation, and modular add/subtract.
