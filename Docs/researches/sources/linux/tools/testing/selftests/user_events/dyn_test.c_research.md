# Research: sources/linux/tools/testing/selftests/user_events/dyn_test.c

## Purpose
Compares dynamic_events parsing and direct user_events ABI parsing for accepted field types, rejected syntax, struct size rules, and format matching.

## Important APIs/Data Structures
Uses `dynamic_events`, `user_events_data`, `struct user_reg`, `struct user_unreg`, `parse_dyn`, `parse_abi`, `parse`, and match macros `TEST_MATCH`, `TEST_NMATCH`, `TEST_PARSE`, `TEST_NPARSE`.

## Control Flow
Fixture setup checks user_events availability. Tests write candidate definitions to dynamic_events, register equivalent ABI definitions, delete events, then compare parser success/failure and format compatibility.

## Dependencies
Depends on tracefs mounted at `/sys/kernel/tracing`, root privileges, `linux/user_events.h`, kselftest harness APIs, and normal libc/syscall support. Individual tests also use ftrace, dynamic_events, perf_event, fork/clone, or mmap as described.

## Integration Points
Part of the user_events selftests directory built by its Makefile. It verifies the kernel user_events ABI from userspace through tracefs files, ioctls, generated trace events, and selftest fixture conventions.

## Risks
The tests are stateful against global tracefs event names such as `__test_event` or `__abi_event`; failed cleanup can affect later tests. Runtime behavior depends on permissions, tracefs mount state, and exact kernel error codes/string formats.

## Test/Build Signals
Builds through `TEST_GEN_PROGS` in the user_events Makefile. Runtime uses kselftest harness pass/fail/skip results; skips occur when root, tracefs, or user_events support is missing.
