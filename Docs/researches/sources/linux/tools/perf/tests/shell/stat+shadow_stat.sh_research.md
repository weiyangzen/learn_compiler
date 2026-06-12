# Research: sources/linux/tools/perf/tests/shell/stat+shadow_stat.sh

## Purpose
Checks shadow-stat metric emission for global and no-aggregation `perf stat` modes. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "perf stat metrics (shadow stat) test".

## Important APIs/Data Structures
- Shell functions: `test_global_aggr`, `test_no_aggr`.
- Important shell state includes `THRESHOLD` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `stat`.
- External utilities used for assertions or setup include `grep`, `awk`, `stat`, `sleep`.

## Control Flow
- performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; runs the main checks in this order: `test_global_aggr`, `test_no_aggr`.
- Representative skip/failure gates include: `perf stat -a true > /dev/null 2>&1 || exit 2`; `perf stat -a -e cycles sleep 1 2>&1 | grep -e cpu_core && exit 2`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; string-based assertions may be brittle when perf output wording or column layout changes; timing-sensitive workload startup and shutdown can be flaky on slow or heavily loaded systems.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`; the strongest signal is round-tripping collected perf data into another perf command and matching expected output.
