# Research: sources/linux/tools/testing/selftests/net/lib/py/ksft.py

## Purpose
`ksft.py` is the Python kselftest mini-framework for networking tests. It provides assertions, TAP/KTAP output, test filtering/listing, variants, disruptive-test gating, cleanup/defer flushing, and final process exit status.

## Important APIs/Data Structures
- Exception classes `KsftFailEx`, `KsftSkipEx`, `KsftXfailEx`, and `KsftTerminate`.
- Assertion helpers such as `ksft_eq`, `ksft_true`, `ksft_in`, `ksft_ge`, and `ksft_raises`.
- `ktap_result`, `ksft_pr`, `ksft_run`, and `ksft_exit` implement TAP output and exit code aggregation.
- `KsftNamedVariant`, `KsftCaseFunction`, and `ksft_variants` support parameterized test cases.
- Global state includes `KSFT_RESULT`, `KSFT_RESULT_ALL`, and `KSFT_DISRUPTIVE`.

## Control Flow
`ksft_run` parses `-h`, `-l`, `-t`, and `-T`, generates the enabled case list, installs a SIGTERM handler, prints a TAP plan, runs each case with defer enabled, catches skip/xfail/fail/interrupt paths, flushes deferred cleanup, emits one result per case, then prints totals. `ksft_exit` exits nonzero if any case failed.

## Dependencies
It depends on Python standard modules plus `lib.py.utils` for the global defer queue. Colorized output depends on TTY and environment checks.

## Integration Points
Python tests such as `link_netns.py` call `ksft_run([...])` and assertions from this module. `utils.defer` is only legal while `ksft_run` has armed the defer queue.

## Risks
The framework uses global state and disallows multiple `ksft_run` calls. Defer cleanup exceptions are converted into failed results but interrupted cleanup may still leave resources behind. Eager stack inspection in `_fail` assumes checks run beneath `ksft_run`.

## Test/Build Signals
Successful tests emit `TAP version 13`, a plan, `ok`/`not ok` lines named after cases, and a zero exit from `ksft_exit`. Filtering can be validated with `-l`, `-t`, and `-T`.
