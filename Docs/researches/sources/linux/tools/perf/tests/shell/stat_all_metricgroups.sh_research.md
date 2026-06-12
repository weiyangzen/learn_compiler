# Research: sources/linux/tools/perf/tests/shell/stat_all_metricgroups.sh

## Purpose
Runs `perf stat` against all metric groups advertised by `perf list` subject to privilege restrictions. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "perf all metricgroups test".

## Important APIs/Data Structures
- Shell functions: `ParanoidAndNotRoot`.
- Important shell state includes `system_wide_flag`, `skip` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `all`, `list`, `stat`.
- External utilities used for assertions or setup include `stat`, `sleep`.

## Control Flow
- defines helpers and is intended to be sourced or executed by a wrapper that calls those helpers.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Integrates with cgroup-related perf options and may depend on mounted writable cgroup hierarchies.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; timing-sensitive workload startup and shutdown can be flaky on slow or heavily loaded systems.

## Test/Build Signals
- success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`; the strongest signal is round-tripping collected perf data into another perf command and matching expected output.
