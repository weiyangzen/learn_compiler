# Research: sources/linux/samples/seccomp/dropper.c

## Purpose
Run another program under a seccomp filter that returns a specified errno or kills a specified syscall on a specified architecture.

## Important APIs/Data Structures
Uses `struct sock_filter`, `struct sock_fprog`, `seccomp_data.arch`, `seccomp_data.nr`, `SECCOMP_RET_ERRNO`, `SECCOMP_RET_KILL`, `PR_SET_NO_NEW_PRIVS`, and `execv`.

## Control Flow
Main parses `<arch> <syscall_nr> <errno> <prog> [args]`, installs a filter that matches architecture and syscall number, then `execv`s the target program. If errno is `-1`, the match action is kill instead of errno.

## Dependencies
Requires seccomp filter support and audit architecture constants.

## Integration Points
Acts as a wrapper around arbitrary programs to test syscall-denial behavior.

## Risks
Incorrect architecture or syscall numbers silently leave the target mostly unrestricted. The filter applies after `execv`, so denied syscalls in the target may break dynamic loader behavior depending on selection.

## Test/Build Signals
Builds as `dropper`; usage output includes I386 and X86_64 audit architecture hints.
