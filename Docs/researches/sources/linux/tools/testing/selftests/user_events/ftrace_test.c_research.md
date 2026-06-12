# Research: sources/linux/tools/testing/selftests/user_events/ftrace_test.c

## Purpose
Exercises user_events integration with ftrace: event registration, ftrace writes, empty events, fault-tolerant write handling, dynamic string validation, and generated print formats.

## Important APIs/Data Structures
Uses tracefs files `user_events_data`, `user_events_status`, event `enable`, `trace`, and `format`; helpers `trace_bytes`, `get_print_fmt`, `clear`, and `check_print_fmt`; and `writev` event payloads.

## Control Flow
Each fixture opens tracing data/status files. Tests register events, enable/disable them, write indexed payloads, inspect trace byte growth, validate error codes for bad writes, and compare `print fmt:` strings.

## Dependencies
Depends on tracefs mounted at `/sys/kernel/tracing`, root privileges, `linux/user_events.h`, kselftest harness APIs, and normal libc/syscall support. Individual tests also use ftrace, dynamic_events, perf_event, fork/clone, or mmap as described.

## Integration Points
Part of the user_events selftests directory built by its Makefile. It verifies the kernel user_events ABI from userspace through tracefs files, ioctls, generated trace events, and selftest fixture conventions.

## Risks
The tests are stateful against global tracefs event names such as `__test_event` or `__abi_event`; failed cleanup can affect later tests. Runtime behavior depends on permissions, tracefs mount state, and exact kernel error codes/string formats.

## Test/Build Signals
Builds through `TEST_GEN_PROGS` in the user_events Makefile. Runtime uses kselftest harness pass/fail/skip results; skips occur when root, tracefs, or user_events support is missing.
