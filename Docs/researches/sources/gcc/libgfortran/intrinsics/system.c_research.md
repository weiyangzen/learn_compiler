# Research: sources/gcc/libgfortran/intrinsics/system.c

## Purpose
Implements the legacy `SYSTEM` intrinsic by executing a shell command after flushing libgfortran I/O state.

## Important APIs and Data Structures
- `system_sub(...)`: subroutine form with optional integer status.
- `PREFIX(system)(...)`: function form returning the status directly.
- `flush_all_units()`: runtime hook invoked before running the shell command.

## Control Flow
The subroutine form duplicates the Fortran command string with `fc_strdup`, flushes all open units, calls the host `system()` function, frees the duplicated command, and stores the returned status if requested. The function form simply forwards through the subroutine helper and returns the resulting status.

## Dependencies
- `libgfortran.h` for `fc_strdup`, `flush_all_units`, export helpers, and integer typedefs.
- The host C library `system()` function.

## Integration Points
This is one of the runtime’s direct process-environment bridges. Flushing all units before execution is an important integration point with the I/O subsystem so buffered Fortran output is visible to child commands.

## Risks
- Command interpretation is delegated entirely to the host shell, so semantics and security characteristics are platform-dependent.
- The returned status is the raw `system()` status word, not a normalized exit code.
- There is no explicit unsupported-platform path here; portability assumes `system()` exists.

## Test/Build Signals
Important signals include pre-command flush behavior, optional vs. returned status handling, and consistent treatment of trailing blanks in Fortran command strings. Integration tests should observe both command side effects and Fortran buffered output ordering.
