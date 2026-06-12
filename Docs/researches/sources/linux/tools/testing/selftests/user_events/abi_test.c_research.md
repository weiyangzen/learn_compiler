# Research: sources/linux/tools/testing/selftests/user_events/abi_test.c

## Purpose
Validates the user_events ioctl ABI for enablement bits, registration flags, bit-size limits, multi-format events, fork copy-on-write updates, and clone shared-VM updates.

## Important APIs/Data Structures
Uses `struct user_reg`, `struct user_unreg`, `DIAG_IOCSREG`, `DIAG_IOCSUNREG`, `DIAG_IOCSDEL`, tracefs enable files, globbing for multi-format event directories, and fixture fields `check`, `check_long`, and `umount`.

## Control Flow
Fixture setup mounts/checks tracefs, clears enable state, and each `TEST_F` registers events, toggles enable files, checks memory enable bits, unregisters/deletes events, or forks/clones children to observe propagation.

## Dependencies
Depends on tracefs mounted at `/sys/kernel/tracing`, root privileges, `linux/user_events.h`, kselftest harness APIs, and normal libc/syscall support. Individual tests also use ftrace, dynamic_events, perf_event, fork/clone, or mmap as described.

## Integration Points
Part of the user_events selftests directory built by its Makefile. It verifies the kernel user_events ABI from userspace through tracefs files, ioctls, generated trace events, and selftest fixture conventions.

## Risks
The tests are stateful against global tracefs event names such as `__test_event` or `__abi_event`; failed cleanup can affect later tests. Runtime behavior depends on permissions, tracefs mount state, and exact kernel error codes/string formats.

## Test/Build Signals
Builds through `TEST_GEN_PROGS` in the user_events Makefile. Runtime uses kselftest harness pass/fail/skip results; skips occur when root, tracefs, or user_events support is missing.
