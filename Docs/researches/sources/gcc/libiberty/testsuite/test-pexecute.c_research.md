# Research: sources/gcc/libiberty/testsuite/test-pexecute.c

## Purpose
Acts as a self-hosting integration test for the `pex_*`, `pexecute`, and `pwait` process-execution APIs by re-invoking itself in different child modes.

## Important APIs/Data Structures
Important helpers are `fatal_error`, `error`, `check_line`, `do_cmd`, and the `TEST_PEX_*` macros that wrap repeated `pex_init`, `pex_run`, `pex_get_status`, and `pex_read_output` patterns. Key runtime data includes `subargv`, `statuses`, temporary file names, and the `error_count` accumulator.

## Control Flow
With no command-line subcommand, `main` runs a suite of scenarios: successful exit, failing exit, abort signal handling, pipe-based echo, empty argument preservation, two-stage pipelines with temporary file cleanup, saved temporary files, stderr redirection via `echoerr`, and the legacy `pexecute`/`pwait` interface. If invoked with a subcommand, `do_cmd` behaves like a tiny child utility and implements modes such as `exit`, `error`, `abort`, `echo`, `echoerr`, `copy`, and `write`.

## Dependencies
Includes `config.h`, `ansidecl.h`, `libiberty.h`, stdio/signal/errno/string/sys-types/stdlib/unistd/wait/time/resource headers, and relies heavily on libiberty process APIs plus `xstrerror`.

## Integration Points
This is the strongest end-to-end validation path for libiberty's process management layer. It checks both the newer `pex_obj` interface and the older `pexecute` compatibility entry points.

## Risks
Some expectations are platform-sensitive, especially signal semantics, `abort` behavior, and temporary-file handling on mingw or unusual wait implementations. The test also assumes it can re-exec `./test-pexecute` from the build directory layout set by the Makefile.

## Test/Build Signals
`testsuite/Makefile.in` builds and runs the binary in `check-pexecute`. The file also contains explicit trace output support via `-t`, which is useful when debugging failures.
