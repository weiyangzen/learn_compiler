# Research: sources/linux/lib/crypto/mpi/mpi-sub-ui.c

## Purpose
`mpi-sub-ui.c` subtracts an unsigned machine-word value from an MPI and stores the signed result.

## Important APIs/Data Structures
- `mpi_sub_ui(MPI w, MPI u, unsigned long vval)` is the exported API.
- Uses `mpihelp_add_1()` when subtracting from a negative MPI, because `(-u) - v` increases the negative magnitude.
- Uses `mpihelp_sub_1()` when subtracting from a nonnegative MPI.
- Uses `mpi_normalize()` to trim the result.

## Control Flow
If `u` is zero, the result is `-vval`. Otherwise the destination is resized to allow a carry. Negative `u` becomes negative magnitude addition. Positive `u` either flips sign when a single-limb `u` is smaller than `vval`, or subtracts the word from the magnitude.

## Dependencies
- Includes `linux/export.h` and `mpi-internal.h`.
- Depends on the limb helpers from `mpi-inline.h`.

## Integration Points
Provides a small but useful public MPI operation for callers that mix MPI values and native unsigned constants.

## Risks
The exact comparison for the positive case is only single-limb; the code relies on multi-limb positive `u` always being at least as large as `vval`. Allocation failure maps to `-ENOMEM`.

## Test/Build Signals
Build exports `mpi_sub_ui`. Tests should cover zero input, subtracting zero, positive underflow into negative, negative inputs, multi-limb positives, and result normalization after borrow.
