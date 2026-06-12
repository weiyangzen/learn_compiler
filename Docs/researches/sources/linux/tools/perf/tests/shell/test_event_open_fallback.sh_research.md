# Research: sources/linux/tools/perf/tests/shell/test_event_open_fallback.sh

## Purpose
Verifies event-open fallback behavior when precise-ip settings must be reduced. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "Perf event open fallback test".

## Important APIs/Data Structures
- Shell functions: `perf_record`, `test_decrease_precise_ip`, `test_decrease_precise_ip_complicated`, `count_result`.
- Important shell state includes `skip_cnt`, `ok_cnt`, `err_cnt` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `record`, `list`.
- External utilities used for assertions or setup include `grep`.

## Control Flow
- performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; runs the main checks in this order: `test_decrease_precise_ip`, `test_decrease_precise_ip_complicated`.
- Representative skip/failure gates include: `skip_cnt=0`; `perf list pmu | grep -q 'cycles' || return 2`; `return 2`; `perf list pmu | grep -q 'mem-loads-aux' || return 2`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; string-based assertions may be brittle when perf output wording or column layout changes.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`.
