# Research: sources/linux/tools/testing/selftests/user_events/user_events_selftests.h

## Purpose
Provides shared tracefs/user_events availability checks and fixture setup/teardown macros for the user_events test suite.

## Important APIs/Data Structures
Defines `tracefs_unmount`, `tracefs_enabled`, `user_events_enabled`, `USER_EVENT_FIXTURE_SETUP`, and `USER_EVENT_FIXTURE_TEARDOWN`.

## Control Flow
Setup checks root, tracefs mount/access, attempts to mount tracefs if needed, verifies `/sys/kernel/tracing/user_events_data`, and either skips, fails, or records that teardown must unmount tracefs.

## Dependencies
Depends on tracefs mounted at `/sys/kernel/tracing`, root privileges, `linux/user_events.h`, kselftest harness APIs, and normal libc/syscall support. Individual tests also use ftrace, dynamic_events, perf_event, fork/clone, or mmap as described.

## Integration Points
Part of the user_events selftests directory built by its Makefile. It verifies the kernel user_events ABI from userspace through tracefs files, ioctls, generated trace events, and selftest fixture conventions.

## Risks
The tests are stateful against global tracefs event names such as `__test_event` or `__abi_event`; failed cleanup can affect later tests. Runtime behavior depends on permissions, tracefs mount state, and exact kernel error codes/string formats.

## Test/Build Signals
Builds through `TEST_GEN_PROGS` in the user_events Makefile. Runtime uses kselftest harness pass/fail/skip results; skips occur when root, tracefs, or user_events support is missing.
