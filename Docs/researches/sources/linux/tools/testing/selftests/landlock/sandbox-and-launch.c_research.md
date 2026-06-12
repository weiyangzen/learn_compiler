# Research: sources/linux/tools/testing/selftests/landlock/sandbox-and-launch.c

## Purpose
Small helper executable that installs a Landlock signal-scoped domain, synchronizes with a parent over pipes, then `execve()`s another program.

## Important APIs/Data Structures
Uses `landlock_ruleset_attr.scoped = LANDLOCK_SCOPE_SIGNAL`, `landlock_create_ruleset`, `landlock_restrict_self`, `prctl(PR_SET_NO_NEW_PRIVS)`, pipe file descriptors from argv, and `execve`.

## Control Flow
The program expects three user arguments after argv[0]: target program and two pipe fd numbers. It creates/enforces the signal-scope ruleset, writes one byte to signal readiness, waits for parent acknowledgement, shifts argv entries, and executes the requested binary.

## Dependencies
Depends on `wrappers.h` for Landlock syscall wrappers and on the parent test to provide valid inherited pipe descriptors.

## Integration Points
Used by Landlock layout tests outside this file set as a controlled sandboxer/launcher that can prove it became scoped before the parent performs follow-up operations.

## Risks
Argument order is strict and errors are only reported on stderr. The `execve()` environment is intentionally `NULL`, which may matter for launched programs expecting environment variables.

## Test/Build Signals
Successful behavior is a zero-error sandbox setup, one-byte pipe synchronization, and replacement by the target executable. Failures return `1` with perror-style diagnostics.
