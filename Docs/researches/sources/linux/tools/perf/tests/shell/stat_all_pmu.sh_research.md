# Research: sources/linux/tools/perf/tests/shell/stat_all_pmu.sh

## Purpose
Runs `perf stat` over PMU events listed by perf and records unsupported or failing events. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "perf all PMU test (exclusive)".

## Important APIs/Data Structures
- Shell functions: `trap_cleanup`.
- Important shell state includes `result` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `all`, `list`, `stat`, `bench`.
- External utilities used for assertions or setup include `grep`, `sed`, `stat`.

## Control Flow
- defines helpers and is intended to be sourced or executed by a wrapper that calls those helpers; installs trap-based cleanup for normal exits and interrupted runs.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path; string-based assertions may be brittle when perf output wording or column layout changes.

## Test/Build Signals
- success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`; the strongest signal is round-tripping collected perf data into another perf command and matching expected output.
