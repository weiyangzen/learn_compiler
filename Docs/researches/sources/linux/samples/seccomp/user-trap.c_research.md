# Research: sources/linux/samples/seccomp/user-trap.c

## Purpose
Demonstrate seccomp user notifications by brokering unprivileged `mount` syscalls through a privileged monitor.

## Important APIs/Data Structures
Uses `seccomp(SECCOMP_SET_MODE_FILTER, SECCOMP_FILTER_FLAG_NEW_LISTENER)`, `SECCOMP_RET_USER_NOTIF`, `seccomp_notif`, `seccomp_notif_resp`, `SECCOMP_IOCTL_NOTIF_RECV/SEND/ID_VALID`, Unix socket fd passing, and `/proc/<pid>/mem`.

## Control Flow
Main creates a socketpair and forks a worker. The worker installs a listener filter for `mount`, drops to uid 1000, sends the listener fd to the parent, and attempts denied and allowed mounts. The parent forks a tracer that receives notifications, validates the syscall, reads source/target strings from the worker memory, allows only bind mounts under `/tmp`, performs the mount itself, and replies.

## Dependencies
Requires seccomp user notification support, mount privileges in the monitor, `/proc/<pid>/mem`, and Unix domain fd passing.

## Integration Points
Shows interaction between seccomp, process supervision, ptrace-like memory inspection, mount policy, and notification ioctls.

## Risks
The code highlights TOCTOU concerns and uses `ID_VALID` after opening task memory. It is still sample policy and should not be reused as a production sandbox.

## Test/Build Signals
Builds as `user-trap`; successful runtime exits zero after the worker's allowed bind mount and cleanup.
