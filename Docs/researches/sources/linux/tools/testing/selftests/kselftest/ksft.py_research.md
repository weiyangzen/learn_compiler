# Research: sources/linux/tools/testing/selftests/kselftest/ksft.py

## Purpose

`ksft.py` is a small Python equivalent of core kselftest result helpers for Python-based selftests. It emits TAP-style output, tracks pass/fail/skip counts, and exits with kselftest pass/fail codes.

## Important APIs and Data Structures

- Globals: `ksft_cnt`, `ksft_num_tests`, and `ksft_test_number`.
- Exit constants: `KSFT_PASS`, `KSFT_FAIL`, and `KSFT_SKIP`.
- Output helpers: `print_header()`, `set_plan()`, `print_cnts()`, and `print_msg()`.
- Result helpers: `_test_print()`, `test_result_pass()`, `test_result_fail()`, `test_result_skip()`, and `test_result()`.
- Exit helpers: `finished()`, `exit_fail()`, and `exit_pass()`.

## Control Flow

A Python selftest imports the module, prints a header and plan, calls result helpers to emit numbered `ok`/`not ok` lines and update counters, then calls `finished()` or an explicit exit helper. `finished()` exits pass when pass plus skip equals the planned count; otherwise it exits fail.

## Dependencies

It depends only on Python's `sys` module and standard print/exit behavior.

## Integration Points

Python selftests can use this module to match the C and shell kselftest output conventions consumed by the common runner.

## Risks

The helper tracks only pass/fail/skip and prints zeroes for xfail/xpass/error totals, so tests needing richer result classes require additional logic. `finished()` does not consider failures separately from plan completion beyond the pass-plus-skip comparison.

## Test and Build Signals

Signals are correctly formatted TAP version, plan, result lines, totals, and process exit codes from Python selftests using this helper.
