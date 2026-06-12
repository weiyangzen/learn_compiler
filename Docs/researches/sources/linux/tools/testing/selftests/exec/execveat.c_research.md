# Research: sources/linux/tools/testing/selftests/exec/execveat.c

## Purpose
Broad regression suite for `execveat(2)` path, fd, flag, script, symlink, long-path, and process-comm semantics.

## Important APIs/Data Structures
`syscall(__NR_execveat)`, `AT_EMPTY_PATH`, `AT_SYMLINK_NOFOLLOW`, `fork`, `waitpid`, `sendfile`, `O_PATH`, symlinks, fifo creation, `/proc/self/comm`, and kselftest result helpers.

## Control Flow
When invoked with test arguments it behaves as the exec target and exits with the final argument or validates `/proc/self/comm`. Otherwise it creates prerequisites, checks syscall availability, opens many fd variants, runs successful execs in children for relative, absolute, fd, O_PATH, symlink, renamed, and deleted cases, checks expected failures for invalid flags/paths/non-executables/bad fds, tests scripts with CLOEXEC interactions, exercises near-`PATH_MAX` names, and validates comm naming.

## Dependencies
Requires generated fixtures `script`, `execveat.symlink`, `execveat.denatured`, `subdir`, shell interpreter for script tests, and kernel `execveat` support.

## Integration Points
Central exec ABI selftest built by the exec Makefile.

## Risks
Long-path tests depend on current path length. Script behavior may vary by shell/interpreter error code, so some checks allow 126 or 127. It mutates and deletes generated fixture copies.

## Test/Build Signals
Sets a plan of 54 tests and emits kselftest pass/fail lines; `ENOSYS` causes skip.
