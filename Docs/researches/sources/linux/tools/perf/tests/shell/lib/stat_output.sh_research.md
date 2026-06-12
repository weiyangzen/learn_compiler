# Research: sources/linux/tools/perf/tests/shell/lib/stat_output.sh

## Purpose
Shared assertions for `perf stat` textual output modes, including aggregation, topology, interval, event, and metric-only formats. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "Return true if perf_event_paranoid is > $1 and not running as root.".

## Important APIs/Data Structures
- Shell functions: `check_no_args`, `check_system_wide`, `check_system_wide_no_aggr`, `check_interval`, `check_event`, `check_per_core`, `check_per_thread`, `check_per_cache_instance`, `check_per_cluster`, `check_per_die`, `check_per_node`, `check_per_socket`, `check_metric_only`.
- Important shell state includes `FILE_LOC`, `FILE_NAME` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `stat`.
- External utilities used for assertions or setup include `grep`, `file`, `stat`.

## Control Flow
- defines helpers and is intended to be sourced or executed by a wrapper that calls those helpers.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; string-based assertions may be brittle when perf output wording or column layout changes.

## Test/Build Signals
- success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`; the strongest signal is round-tripping collected perf data into another perf command and matching expected output.
