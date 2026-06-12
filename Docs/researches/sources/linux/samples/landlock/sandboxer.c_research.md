# Research: sources/linux/samples/landlock/sandboxer.c

## Purpose

Userspace Landlock sandbox manager that executes a command under filesystem, network, and optional IPC/signal scoping restrictions described by environment variables.

## Important APIs and Data Structures

Uses Landlock syscalls `landlock_create_ruleset`, `landlock_add_rule`, `landlock_restrict_self`; environment variables `LL_FS_RO`, `LL_FS_RW`, `LL_TCP_BIND`, `LL_TCP_CONNECT`, `LL_SCOPED`, and `LL_FORCE_LOG`; path and net-port rule attributes; `prctl(PR_SET_NO_NEW_PRIVS)`; and `execvp()` for the target command.

## Control Flow

The program parses environment variables into path, port, and scope rules, probes/sanitizes supported Landlock ABI features, creates a ruleset, populates filesystem and network rules, sets no-new-privs, restricts itself, closes the ruleset fd, and execs the requested command.

## Dependencies

Depends on Landlock kernel ABI, UAPI headers or syscall fallbacks, proc credentials/no-new-privs support, filesystem path fds opened with `O_PATH`, and libc environment/string helpers.

## Integration Points

Built as the `sandboxer` sample and used from a shell by setting `LL_*` variables before the command to confine.

## Risks

Unsupported ABI features must be masked carefully; missing `LL_FS_RO`/`LL_FS_RW` is treated as user error for filesystem restrictions; environment parsing is delimiter-based; confinement applies to the sandboxer process before exec and cannot be loosened afterward.

## Test and Build Signals

Build with Landlock headers. Runtime signals include successful ruleset creation, expected denial/allow behavior for configured paths and ports, clear logs when ABI support is missing, and target command execution under restrictions.
