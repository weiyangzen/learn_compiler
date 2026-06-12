# Research: sources/linux/tools/testing/selftests/user_events/perf_test.c

## Purpose
Validates that user_events tracepoints can be consumed through perf_event tracepoint sampling, including normal payload events and empty events.

## Important APIs/Data Structures
Uses `perf_event_open`, `PERF_TYPE_TRACEPOINT`, `PERF_SAMPLE_RAW`, event `id` and `format` files, `perf_event_mmap_page`, and `struct event` containing write index plus two u32 fields.

## Control Flow
Registers a user_event, reads its tracepoint id/field offset, opens a perf event, mmaps the perf ring, writes the user event, and checks that a `PERF_RECORD_SAMPLE` appears with expected raw field values.

## Dependencies
Depends on tracefs mounted at `/sys/kernel/tracing`, root privileges, `linux/user_events.h`, kselftest harness APIs, and normal libc/syscall support. Individual tests also use ftrace, dynamic_events, perf_event, fork/clone, or mmap as described.

## Integration Points
Part of the user_events selftests directory built by its Makefile. It verifies the kernel user_events ABI from userspace through tracefs files, ioctls, generated trace events, and selftest fixture conventions.

## Risks
The tests are stateful against global tracefs event names such as `__test_event` or `__abi_event`; failed cleanup can affect later tests. Runtime behavior depends on permissions, tracefs mount state, and exact kernel error codes/string formats.

## Test/Build Signals
Builds through `TEST_GEN_PROGS` in the user_events Makefile. Runtime uses kselftest harness pass/fail/skip results; skips occur when root, tracefs, or user_events support is missing.
