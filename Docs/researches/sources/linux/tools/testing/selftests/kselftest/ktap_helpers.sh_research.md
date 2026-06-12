# Research: sources/linux/tools/testing/selftests/kselftest/ktap_helpers.sh

## Purpose

`ktap_helpers.sh` provides shell functions for producing KTAP-compatible output and kselftest exit statuses from shell tests.

## Important APIs and Data Structures

- Counters track total, pass, fail, xfail, xpass, skip, and error outcomes.
- Header/plan helpers: `ktap_print_header()`, `ktap_print_msg()`, `ktap_set_plan()`, and `ktap_skip_all()`.
- Result helpers: `ktap_test_pass()`, `ktap_test_skip()`, `ktap_test_xfail()`, `ktap_test_fail()`, and `ktap_test_result()`.
- Exit/summary helpers: `ktap_exit_fail_msg()`, `ktap_finished()`, and `ktap_print_totals()`.

## Control Flow

Tests source the file, print a header and plan, call result helpers for each case, and call `ktap_finished()` at exit. Result helpers funnel through `__ktap_test()` to print numbered `ok`/`not ok` lines with optional directives and update counters. Finish prints totals and returns an exit code based on fail/error counts and plan completion.

## Dependencies

It depends on POSIX shell arithmetic/string behavior and standard output. It is intended to be sourced, not executed directly.

## Integration Points

`runner.sh` sources this helper for aggregated run output, and scripts such as `kho/vmtest.sh` use it directly for shell-driven tests.

## Risks

Because this is sourced shell state, counter variables share the caller's process and can be accidentally overwritten. Tests must call `ktap_set_plan()` consistently or `ktap_finished()` can classify results incorrectly.

## Test and Build Signals

Signals are KTAP headers/plans, correctly numbered results, accurate totals, and expected pass/fail/skip exit codes from shell selftests.
