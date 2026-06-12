# Research: sources/linux/tools/testing/selftests/net/forwarding/lib_sh_test.sh

## Purpose
Self-tests the forwarding `lib.sh` shell result framework, especially `RET`, `EXIT_STATUS`, expected failures, skips, subtests, and slow-machine xfail handling.

## Important APIs/Data Structures
- `ALL_TESTS`: `test_ret`, `test_exit_status`
- functions: `do_test`, `tpass`, `tfail`, `tfail2`, `txfail`, `pass`, `fail`, `xfail`, `skip`, `slow_xfail`, `ret_tests_run`, `ret_subtest`, `test_ret`, `exit_status_tests_run`, `exit_status_subtest`, `test_exit_status`

## Control Flow
The file defines synthetic pass/fail/xfail/skip helper tests, runs nested `do_test` checks around expected `RET` and `EXIT_STATUS` values, installs `pre_cleanup` as the trap, executes `tests_run`, and exits with the accumulated harness status.

## Dependencies
- sources `lib.sh`
- uses command/helper families `ip`

## Integration Points
Integrates with the forwarding kselftest harness through `lib.sh` conventions: global interface role variables, `RET`/`EXIT_STATUS`, `log_test`, `check_err`/`check_fail`, `setup_wait`, and cleanup traps.

## Risks
Risks are mostly harness semantic drift: a change to `log_test`, skip accounting, subtest behavior, or machine-slow handling can make these expectations stale.

## Test/Build Signals
Passing signals are successful setup, nonzero expected packet counters or pings, `log_test` results without `check_err`/`check_fail`, and final `exit $EXIT_STATUS` equal to zero under kselftest.
