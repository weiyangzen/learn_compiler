# Research: sources/gcc/libgfortran/runtime/pause.c

## Purpose
Implements the obsolescent Fortran `PAUSE` statement by emitting a message and waiting for interactive confirmation to resume.

## Important APIs/data structures
- Static helper `do_pause(void)`.
- Exported entry points `pause_numeric(GFC_INTEGER_8 code)` and `pause_string(char *string, size_t len)`.
- Uses `struct iovec` in the string form for efficient writes.

## Control flow
- `pause_numeric` prints `PAUSE <code>` via `st_printf`, then delegates to `do_pause`.
- `pause_string` prints `PAUSE <string>` with `estr_writev`, then delegates to `do_pause`.
- `do_pause` prompts the user, reads up to 3 characters plus terminator from `stdin` using `fgets`, resumes only on exact `go\n`, otherwise terminates through `stop_string('\0', 0, false)`.

## Dependencies
- Includes `libgfortran.h`, `<string.h>`, and optional `<unistd.h>`.
- Depends on `estr_write`, `estr_writev`, `st_printf`, and `stop_string`.

## Integration points
- Called from compiler-generated code for legacy `PAUSE` statements.
- Reuses the normal stop/termination path for non-resume input.

## Risks
- The implementation assumes interactive stdin; noninteractive environments may block or behave unexpectedly.
- Input parsing is intentionally strict and short, so extra characters or EOF terminate the program.
- `PAUSE` itself is legacy behavior, making this code low-frequency but semantically sensitive.

## Test/build signals
- Tests should validate both numeric and string messages plus resume-versus-stop behavior.
- Because it reads stdin directly, harnesses need scripted input.
- There is no conditional compilation here, so availability depends on the broader runtime build.
