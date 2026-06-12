# Research: sources/linux/tools/testing/selftests/landlock/wrappers.h

## Purpose
Provides direct syscall wrappers for Landlock operations and `gettid` when libc headers do not expose them.

## Important APIs/Data Structures
Defines inline wrappers for `landlock_create_ruleset`, `landlock_add_rule`, `landlock_restrict_self`, and `sys_gettid`, using `syscall()` and `__NR_*` syscall numbers.

## Control Flow
Each wrapper forwards arguments unchanged to the kernel syscall and returns the syscall result.

## Dependencies
Depends on `<linux/landlock.h>`, `<sys/syscall.h>`, and syscall number availability for the target architecture.

## Integration Points
Included by small Landlock helper executables that do not pull in the broader selftest `common.h` helpers.

## Risks
If syscall numbers or Landlock UAPI are unavailable, compilation fails. The wrappers do not add policy checks or errno translation.

## Test/Build Signals
Build success confirms syscall declarations are available. Runtime signal is direct kernel syscall behavior surfaced to callers.
