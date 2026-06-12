# Research: sources/gcc/libgfortran/intrinsics/exit.c

## Purpose
This file implements the `EXIT` intrinsic by terminating the process with an optional integer status.

## Important APIs/Data Structures
It exports `exit_i4` and `exit_i8`, both of which call the C library `exit`.

## Control Flow
Each entry point checks whether the optional status pointer is present and passes either the pointed-to value or zero to `exit`. There is no local cleanup logic besides what the C runtime performs during process exit.

## Dependencies
It depends on `libgfortran.h` and the host `exit` function.

## Integration Points
This is the runtime endpoint for compiler-lowered `EXIT` intrinsic calls. Any flushing or finalization behavior is delegated to the surrounding runtime and C library shutdown sequence.

## Risks
The 8-byte variant passes a `GFC_INTEGER_8` value to `exit`, which ultimately consumes an `int`; truncation is therefore host/C-library defined. Process termination makes direct automated testing awkward.

## Test/Build Signals
Build coverage is minimal. Runtime tests need subprocess harnesses to observe exit codes without killing the test runner.
