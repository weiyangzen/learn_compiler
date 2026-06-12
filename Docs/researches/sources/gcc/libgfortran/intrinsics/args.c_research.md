# Research: sources/gcc/libgfortran/intrinsics/args.c

## Purpose
This file implements command-line argument intrinsics spanning older g77 compatibility (`GETARG`, `IARGC`) and Fortran 2003 routines (`GET_COMMAND`, `GET_COMMAND_ARGUMENT`, `COMMAND_ARGUMENT_COUNT` via compiler lowering).

## Important APIs/Data Structures
Key exports are `getarg_i4`, `getarg_i8`, `iargc`, `get_command_argument_i4`, `get_command_argument_i8`, `get_command_i4`, and `get_command_i8`. All of them rely on `get_args(&argc, &argv)` from the runtime to access the process argument vector.

## Control Flow
The compatibility wrappers blank-fill the destination string and copy as much of the selected argument as fits. The F2003 routines layer explicit length and status reporting on top: `get_command_argument_*` validates the requested index, reports `GFC_GC_FAILURE` or `GFC_GC_VALUE_TOO_SHORT`, and optionally returns the full logical argument length. `get_command_*` concatenates all arguments into one blank-padded Fortran string while tracking truncation and total logical length.

## Dependencies
The file depends on `libgfortran.h`, `<string.h>`, and runtime argument capture via `get_args`.

## Integration Points
This file is the bridge between the C process model and Fortran intrinsic semantics. The compiler depends on the exact status-code behavior, especially for `GET_COMMAND_ARGUMENT` and `COMMAND_ARGUMENT_COUNT`.

## Risks
Indices are interpreted against the runtime `argv` layout, including program name handling differences between old and new intrinsics. Truncation handling is subtle because Fortran requires blank-padding while also reporting the untruncated logical length. Large argument counts are truncated to 32-bit in the `i4` variants by design.

## Test/Build Signals
There are no platform feature guards here beyond the generic runtime support. Good tests should cover zero-length buffers, invalid argument numbers, truncation status, complete command reconstruction, and parity between `i4` and `i8` wrappers.
