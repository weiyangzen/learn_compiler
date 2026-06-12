# Research: sources/gcc/libgfortran/intrinsics/unlink.c

## Purpose
Implements the `UNLINK` intrinsic as both subroutine and function forms, deleting filesystem entries named by Fortran CHARACTER arguments.

## Important APIs and Data Structures
- `unlink_i4_sub`, `unlink_i8_sub`: subroutine entry points with status output.
- `PREFIX(unlink)`: function form returning a 4-byte status.
- `fc_strdup(...)`: used to make a null-terminated C path.

## Control Flow
The 4-byte subroutine duplicates the Fortran path, calls `unlink(2)`, frees the temporary string, and stores either `0` or `errno` in `STATUS`. The 8-byte subroutine delegates through the 4-byte form and widens the status. The function form delegates through `unlink_i4_sub`.

## Dependencies
- `libgfortran.h` for string duplication, types, and export macros.
- `<unistd.h>` and `<errno.h>`.

## Integration Points
Like `rename.c` and `symlnk.c`, this is part of the runtime’s filesystem intrinsic layer. Frontend lowering selects the appropriate exported form based on the Fortran interface.

## Risks
- Error reporting is raw `errno`.
- The function interface only exposes a 4-byte return value even though an 8-byte subroutine variant exists.

## Test/Build Signals
Checks should include deletion success, nonexistent-path errors, status widening in the 8-byte subroutine form, and path conversion from blank-padded Fortran strings.
