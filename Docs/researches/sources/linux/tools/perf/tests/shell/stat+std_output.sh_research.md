# Research: sources/linux/tools/perf/tests/shell/stat+std_output.sh

## Purpose
Validates default human-readable `perf stat` output using the shared stat output assertions. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "perf stat STD output linter".

## Important APIs/Data Structures
- Shell functions: `cleanup`, `trap_cleanup`.
- Important shell state includes `stat_output`, `event_name`, `event_metric`, `skip_metric`, `perf_cmd`, `skip_test` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `stat`.
- Sourced helpers: `$(dirname $0)"/lib/stat_output.sh`.
- External utilities used for assertions or setup include `stat`, `mktemp`.

## Control Flow
- loads shared helper libraries before running feature checks; performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; runs the main checks in this order: `cleanup`; installs trap-based cleanup for normal exits and interrupted runs; creates temporary files or directories and removes them during cleanup.
- Representative skip/failure gates include: `skip_metric=("tma_" "TopdownL1")`; `for i in "${!skip_metric[@]}"; do`; `[[ "$y" == *"${skip_metric[$i]}"* ]] && break`; `[[ "$y" == *"${skip_metric[$i]}"* ]] && continue`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Reuses local shell libraries so changes in shared helpers can affect this test without edits to this file.
- Produces temporary perf data or textual output that is immediately consumed by `perf report`, `perf script`, `perf stat report`, or grep/awk validators.
- Integrates with cgroup-related perf options and may depend on mounted writable cgroup hierarchies.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`; the strongest signal is round-tripping collected perf data into another perf command and matching expected output.
