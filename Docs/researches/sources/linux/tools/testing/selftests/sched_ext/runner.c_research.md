# Research: sources/linux/tools/testing/selftests/sched_ext/runner.c

## Purpose
Implements the serial sched_ext test runner that executes constructor-registered tests and emits KTAP-like results.

## Important APIs/Data Structures
Maintains `__scx_tests[MAX_SCX_TESTS]`, status enum mapping, CLI flags `-t`, `-s`, `-l`, `-q`, signal-driven `exit_req`, and registration API `scx_test_register()`.

## Control Flow
Main parses options, configures libbpf strict mode, validates filters, lists or runs tests in registration order, optionally suppresses skipped output, invokes setup/run/cleanup through `run_test()`, prints per-test preamble/result, summarizes pass/skip/fail lists, and exits nonzero on failure. Constructors in each testcase call `scx_test_register()` before main.

## Dependencies
Depends on libbpf, `scx_test.h`, C constructors from linked test objects, signals, and all sched_ext test objects being linked into the runner.

## Integration Points
Central integration point for every sched_ext C test file listed in the makefile.

## Risks
Tests must be serial because only one host-wide sched_ext scheduler can be loaded. A setup failure skips cleanup by design, so setup callbacks must clean partial resources before returning failure.

## Test/Build Signals
Build signal is successful runner linkage. Runtime pass is zero failed tests in the summary.
