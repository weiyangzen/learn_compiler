# Research: sources/gcc/libgfortran/intrinsics/chdir.c

## Purpose
This file implements the `CHDIR` intrinsic and its status-returning wrappers.

## Important APIs/Data Structures
Exports include `chdir_i4_sub`, `chdir_i8_sub`, `chdir_i4`, and `chdir_i8`. The helpers use `fc_strdup` to convert the Fortran directory string into a C pathname and translate `chdir(2)` results into integer status codes.

## Control Flow
Both subroutine forms duplicate the incoming path, call `chdir`, free the temporary string, and write either `0` or `errno` to the optional status argument. The function forms simply call the corresponding subroutine wrapper and return the computed status.

## Dependencies
The file depends on `libgfortran.h`, `<errno.h>`, and `<unistd.h>` when `HAVE_CHDIR` is available.

## Integration Points
This is part of the runtime’s OS utility intrinsic set. It follows the common libgfortran pattern of providing both INTEGER(KIND=4) and INTEGER(KIND=8) entry points over one system-call implementation.

## Risks
Behavior is fully host-dependent and process-global because changing the current working directory affects the entire process. There is also no special handling for embedded NULs or paths longer than host limits beyond what `fc_strdup` and `chdir` already enforce.

## Test/Build Signals
Compilation is gated by `HAVE_CHDIR`. Runtime tests should cover successful directory changes, nonexistent paths, blank-padded arguments, and consistency between subroutine and function forms.
