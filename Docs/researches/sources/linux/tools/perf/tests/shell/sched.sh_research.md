# Research: sources/linux/tools/perf/tests/shell/sched.sh

## Purpose
Exercises `perf sched` record, latency, script, map, and timehist flows using controlled noploop workloads. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "perf sched tests".

## Important APIs/Data Structures
- Shell functions: `cleanup`, `trap_cleanup`, `start_noploops`, `cleanup_noploops`, `test_sched_record`, `test_sched_latency`, `test_sched_script`, `test_sched_map`, `test_sched_timehist`.
- Important shell state includes `perfdata`, `PID1`, `PID2` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `sched`, `test`.
- External utilities used for assertions or setup include `grep`, `taskset`, `sleep`, `mktemp`.

## Control Flow
- performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; runs the main checks in this order: `cleanup`, `start_noploops`, `cleanup_noploops`, `test_sched_record`, `test_sched_latency`, `test_sched_script`, `test_sched_map`, `test_sched_timehist`; installs trap-based cleanup for normal exits and interrupted runs; creates temporary files or directories and removes them during cleanup.
- Representative skip/failure gates include: `exit 2`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Produces temporary perf data or textual output that is immediately consumed by `perf report`, `perf script`, `perf stat report`, or grep/awk validators.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path; string-based assertions may be brittle when perf output wording or column layout changes; timing-sensitive workload startup and shutdown can be flaky on slow or heavily loaded systems.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`.
