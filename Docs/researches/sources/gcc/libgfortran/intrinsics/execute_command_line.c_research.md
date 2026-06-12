# Research: sources/gcc/libgfortran/intrinsics/execute_command_line.c

## Purpose
This file implements the standard `EXECUTE_COMMAND_LINE` intrinsic, supporting synchronous execution everywhere and asynchronous execution when the host provides `posix_spawn` or `fork`.

## Important APIs/Data Structures
The main internal worker is `execute_command_line(...)`, with public wrappers `execute_command_line_i4` and `execute_command_line_i8`. Status handling is encoded by the enum values `EXEC_SYNCHRONOUS`, `EXEC_NOERROR`, `EXEC_SYSTEMFAILED`, `EXEC_CHILDFAILED`, and `EXEC_INVALIDCOMMAND`, plus a small `cmdmsg_values` table.

## Control Flow
The worker converts the Fortran command string to a C string, flushes all Fortran I/O units, and then branches on synchronous versus asynchronous execution. Asynchronous mode installs a `SIGCHLD` handler when supported and launches `/bin/sh -c <cmd>` via `posix_spawn` or a `fork`/`system` fallback without waiting. Synchronous mode calls `system`, classifies special shell exit codes such as 126/127 (and MinGW’s 9009), writes `cmdstat`/`exitstat`, and copies a status message back into the optional Fortran string if needed.

## Dependencies
It depends on `libgfortran.h`, `<string.h>`, optional `<unistd.h>`, `<sys/wait.h>`, `<spawn.h>`, `<signal.h>`, host shell behavior, and runtime helpers like `flush_all_units`, `fc_strdup`, `fstrcpy`, and `runtime_error`.

## Integration Points
This file is the command-execution boundary for standard Fortran code. It intentionally mediates between Fortran optional arguments and host process APIs, including shell-based execution semantics rather than `execve`-style direct program launching.

## Risks
Semantics vary substantially by platform and feature set: asynchronous execution is unavailable on some targets, invalid-command detection is shell-code based, and commands always run through the shell. The intrinsic also has side effects on global signal handling via the `SIGCHLD` hook.

## Test/Build Signals
Build coverage depends on `HAVE_POSIX_SPAWN`, `HAVE_FORK`, `HAVE_WAITPID`, and related signal macros. Runtime tests should cover synchronous success/failure, invalid commands, optional `CMDSTAT`/`CMDMSG`, asynchronous launching, and MinGW-specific status handling.
