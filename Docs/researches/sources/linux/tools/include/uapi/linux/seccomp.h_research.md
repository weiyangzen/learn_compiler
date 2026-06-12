# Research: sources/linux/tools/include/uapi/linux/seccomp.h

## Purpose
This header defines the seccomp userspace ABI for installing syscall filters, inspecting action availability, and using seccomp user notifications.

## Important APIs/Data Structures
Key constants include `SECCOMP_MODE_*`, `SECCOMP_SET_MODE_*`, filter flags such as `TSYNC`, `LOG`, `NEW_LISTENER`, and return actions such as `SECCOMP_RET_KILL_PROCESS`, `TRAP`, `ERRNO`, `USER_NOTIF`, `TRACE`, `LOG`, and `ALLOW`. `struct seccomp_data` is the BPF input record containing syscall number, audit architecture, instruction pointer, and six arguments. User notification uses `struct seccomp_notif_sizes`, `struct seccomp_notif`, `struct seccomp_notif_resp`, and `struct seccomp_notif_addfd`.

## Control Flow
Runtime flow is: a task enters seccomp strict or filter mode, BPF evaluates each syscall, and the selected return action determines whether to allow, deny, signal, trace, log, kill, or hand off to a listener. User notification adds a supervisor request/response exchange through ioctls.

## Dependencies
The header includes `<linux/compiler.h>` and `<linux/types.h>`. Filters also depend on classic BPF definitions from other UAPI headers and on audit architecture constants.

## Integration Points
It integrates with `prctl(PR_SET_SECCOMP)`, the `seccomp(2)` syscall, container runtimes, sandbox libraries, syscall brokers, tracers, and LSM/audit logging paths.

## Risks
The header explicitly warns that `SECCOMP_USER_NOTIF_FLAG_CONTINUE` is not a secure policy mechanism because syscall pointer arguments can change while a task is stopped. Action ordering and masks are ABI-sensitive; composing filters incorrectly can choose a less restrictive result than expected.

## Test/Build Signals
Build signals include sandbox/filter code compiling against the structs. Runtime tests should verify action availability, filter installation with and without `no_new_privs`, notification size negotiation, and representative allow/deny/user-notification syscalls.
