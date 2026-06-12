# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/prog_tests_framework.c

## Purpose
This file self-tests the `test_progs` framework accounting and log-output behavior rather than kernel BPF functionality.

## Important APIs/data structures
- `clear_test_state()` resets selected fields in `struct test_state`.
- `test_prog_tests_framework()` uses `env.test_state`, `test__start_subtest()`, `test__end_subtest()`, `test__skip()`, and `test__fail()` to verify counters.
- `dummy_emit()` is a no-op output callback used by later framework checks in the file.

## Control flow
The main visible sequence creates a successful dummy subtest and checks skip/error/subtest counters. It then creates two skipped subtests with the same name and verifies skip and subtest counts. Finally it creates a failed subtest and verifies error count. State is partially cleared between phases so each assertion can fail early without contaminating the next phase.

## Dependencies
Depends on the selftest framework global `env`, `struct test_state`, and helper assertions from `test_progs.h`/`testing_helpers.h`.

## Integration points
This is an internal test of the runner's own state machine and naming/counting behavior. It does not load BPF programs.

## Risks
Because it mutates global test state, incorrect cleanup would affect subsequent tests. The test intentionally returns after first assertion failure in each phase to avoid using reset state after a failure.

## Test/build signals
Pass requires subtest counts, skip counts, and error counts to match expected values after synthetic success, skip, and failure operations.
