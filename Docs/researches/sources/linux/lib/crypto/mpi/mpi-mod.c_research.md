# Research: sources/linux/lib/crypto/mpi/mpi-mod.c

## Purpose
`mpi-mod.c` provides the public modular reduction wrapper for MPI values.

## Important APIs/Data Structures
- `mpi_mod(MPI rem, MPI dividend, MPI divisor)` computes `dividend mod divisor`.
- Delegates all work to `mpi_fdiv_r()`.
- Uses the standard `MPI` object representation from `mpi-internal.h`.

## Control Flow
There is one direct call path: `mpi_mod()` invokes `mpi_fdiv_r()` and returns its status. The underlying function performs truncated division and adjusts the remainder according to signs.

## Dependencies
- Includes `mpi-internal.h`.
- Depends on `mpi-div.c` for the actual floor-remainder semantics.

## Integration Points
Used by modular addition/subtraction and by external MPI users that need canonical modular reduction.

## Risks
This wrapper does no input validation itself; divisor validity and allocation failures are handled or exposed by `mpi_fdiv_r()`.

## Test/Build Signals
Build should compile with the division implementation. Tests should verify positive and negative dividends, divisor aliasing with remainder, and the expected floor-mod behavior.
