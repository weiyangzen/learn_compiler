# Research: sources/linux/tools/testing/selftests/kselftest.h

## Purpose

`kselftest.h` is the C helper API for Linux selftests. It provides TAP/KTAP-style output helpers, result counters, standard kselftest exit codes, skip/fail/pass helpers, debug printing, perror formatting, minimum kernel version checks, and state reset utilities.

## Important APIs and Data Structures

- Exit codes: `KSFT_PASS`, `KSFT_FAIL`, `KSFT_XFAIL`, `KSFT_XPASS`, and `KSFT_SKIP`.
- `struct ksft_count` and globals `ksft_cnt`, `ksft_plan`, and `ksft_debug_enabled` hold result state.
- Output helpers include `ksft_print_header()`, `ksft_set_plan()`, `ksft_print_cnts()`, `ksft_print_msg()`, `ksft_print_dbg_msg()`, and `ksft_perror()`.
- Result helpers include `ksft_test_result_pass()`, `ksft_test_result_fail()`, `ksft_test_result_xfail()`, `ksft_test_result_xpass()`, `ksft_test_result_skip()`, `ksft_test_result_error()`, `ksft_test_result()`, `ksft_test_result_code()`, and `ksft_test_result_report()`.
- Exit helpers include `ksft_exit_pass()`, `ksft_exit_fail()`, `ksft_exit_skip()`, `ksft_exit_fail_msg()`, `ksft_exit_fail_perror()`, `ksft_finished()`, and `ksft_exit()`.

## Control Flow

Tests call `ksft_print_header()` and optionally `ksft_set_plan()`, emit result lines through result helpers that increment counters and test numbers, then call `ksft_finished()` or an exit helper. `ksft_finished()` checks that the counted pass/xfail/skip results match the declared plan and exits pass only when there are no failures/errors and the plan is satisfied.

## Dependencies

The header depends on libc stdio/stdlib/stdarg/errno/string/unistd/sys/utsname APIs, compiler attributes, optional x86 cpuid compatibility definitions, and Linux version reporting from `uname()`.

## Integration Points

Many C selftests include this header directly, while harness-based tests use related kselftest harness headers. Its output format is consumed by `tools/testing/selftests/kselftest/runner.sh` and higher-level kselftest tooling.

## Risks

Because state is held in header-defined static globals, each translation unit has its own counters. Tests that forget to set a plan, increment counters manually, or exit without `ksft_finished()` can produce misleading output. Output format changes can affect runner parsing.

## Test and Build Signals

Signals are clean compilation in many C selftests, TAP header/plan/result lines in expected form, correct totals, correct skip/pass/fail exit codes, and no mismatches between planned and executed result counts.
