# Research: sources/linux/tools/perf/tests/shell/lib/waiting.sh

## Purpose
Shared polling helpers for shell tests that need to wait for perf, workloads, threads, or processes without hard-coded sleeps. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "Wait for PID $1 to have $2 number of threads started".

## Important APIs/Data Structures
- Shell functions: `wait_for_threads`, `wait_for_perf_to_start`, `wait_for_process_to_exit`, `is_running`.
- Important shell state includes `tenths` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `record`, `recording`.
- External utilities used for assertions or setup include `grep`, `file`.

## Control Flow
- defines helpers and is intended to be sourced or executed by a wrapper that calls those helpers.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; string-based assertions may be brittle when perf output wording or column layout changes; timing-sensitive workload startup and shutdown can be flaky on slow or heavily loaded systems.

## Test/Build Signals
- success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`.
