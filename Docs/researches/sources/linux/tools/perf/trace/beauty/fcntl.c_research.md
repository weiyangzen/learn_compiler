# Research: sources/linux/tools/perf/trace/beauty/fcntl.c

## Purpose
This file formats `fcntl` command arguments, selected return values, and command-specific third arguments for perf trace.

## Important APIs/data structures
Important helpers are `fcntl__scnprintf_getfd()`, `syscall_arg__scnprintf_fcntl_getfd()`, `fcntl__scnprintf_getlease()`, `syscall_arg__scnprintf_fcntl_getlease()`, `syscall_arg__scnprintf_fcntl_cmd()`, and `syscall_arg__scnprintf_fcntl_arg()`. It uses `struct strarray` for lease values and relies on generic `strarrays` command formatting through `syscall_arg__scnprintf_strarrays()`.

## Control flow
When formatting the command, the code sets return-value formatters for commands such as `F_GETFL`, `F_GETFD`, `F_DUPFD`, `F_GETOWN`, and `F_GETLEASE`. It masks the third syscall argument for commands that ignore it. When formatting the third argument, it switches on the command value from argument index 1 and chooses fd, FD flags, open flags, pid, lease, hex pointer, or long integer formatting.

## Dependencies
It depends on `beauty.h`, Linux kernel helpers, and `<linux/fcntl.h>` constants. It also depends on external formatters for open flags, file descriptors, pids, hex, and long values.

## Integration points
`beauty.h` exposes `SCA_FCNTL_CMD` and `SCA_FCNTL_ARG`. The command formatter also integrates with return formatting through `syscall_arg__set_ret_scnprintf()`.

## Risks
`fcntl` has many commands and architecture/libc variations; unsupported commands fall back to generic long formatting. Pointer arguments are not dereferenced here, so detailed `struct flock` contents are not shown. Incorrect masks could hide meaningful arguments.

## Test/build signals
Build success confirms fcntl constants and helper prototypes are available. Runtime validation is command-specific formatting for `F_GETFL`, `F_SETFD`, `F_SETFL`, lease commands, and pointer-like commands.
