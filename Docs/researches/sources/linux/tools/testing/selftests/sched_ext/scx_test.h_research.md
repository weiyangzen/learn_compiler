# Research: sources/linux/tools/testing/selftests/sched_ext/scx_test.h

## Purpose
Defines the shared userspace test API used by sched_ext selftest cases and the runner.

## Important APIs/Data Structures
Important data structures and macros include `enum scx_test_status`, `struct scx_test`, `REGISTER_SCX_TEST`, `SCX_ERR`, `SCX_FAIL`, comparison/assertion macros, `SCX_ECODE_VAL`, and `SCX_KIND_VAL`.

## Control Flow
Test files instantiate `struct scx_test`; `REGISTER_SCX_TEST` emits a constructor that calls `scx_test_register()`. Assertion macros print file/line diagnostics and return `SCX_TEST_FAIL`. Enum lookup macros query compatibility metadata for kernel enum values.

## Dependencies
Depends on `scx/common.h`, `scx/compat.h`, errno, and the runner providing `scx_test_register()`.

## Integration Points
This header is the contract between individual testcases and `runner.c`.

## Risks
Assertion macros return from the current function, so they are only safe in functions returning `enum scx_test_status`. Misuse in cleanup or void helpers would be incorrect.

## Test/Build Signals
Build signal is successful inclusion across all sched_ext C tests; runtime signal is consistent pass/fail/skip reporting.
