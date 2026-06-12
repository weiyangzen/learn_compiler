# Research: sources/gcc/libgfortran/intrinsics/fnum.c

## Purpose
This file implements the `FNUM` intrinsic, returning the OS-level file descriptor associated with a Fortran unit.

## Important APIs/Data Structures
It exports `fnum_i4` and `fnum_i8`, both delegating to `unit_to_fd`.

## Control Flow
Each function receives a Fortran unit number by address, passes the dereferenced value to `unit_to_fd`, and returns the resulting descriptor value in the requested integer kind.

## Dependencies
It depends on `libgfortran.h` and the runtime unit-management helper `unit_to_fd`.

## Integration Points
This is a narrow bridge from the Fortran I/O unit abstraction into host file-descriptor space. Correct behavior depends entirely on the surrounding unit table implementation.

## Risks
Not all Fortran units necessarily map cleanly to host file descriptors, so callers inherit any sentinel or error semantics used by `unit_to_fd`. The file itself adds no validation.

## Test/Build Signals
Useful tests would exercise regular external files, preconnected units if supported, and invalid/unopened unit numbers.
