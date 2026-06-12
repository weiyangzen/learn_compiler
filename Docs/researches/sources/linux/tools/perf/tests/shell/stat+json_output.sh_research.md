# Research: sources/linux/tools/perf/tests/shell/stat+json_output.sh

## Purpose
Validates `perf stat -j` JSON output across aggregation, interval, event, topology, and metric-only modes. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "perf stat JSON output linter".

## Important APIs/Data Structures
- Shell functions: `cleanup`, `trap_cleanup`, `check_no_args`, `check_system_wide`, `check_system_wide_no_aggr`, `check_interval`, `check_event`, `check_per_core`, `check_per_thread`, `check_per_cache_instance`, `check_per_cluster`, `check_per_die`, `check_per_node`, `check_per_socket`, `check_metric_only`, `check_for_topology`.
- Important shell state includes `skip_test`, `shelldir`, `pythonchecker`, `stat_output`, `FILE_LOC`, `FILE_NAME` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `stat`.
- Sourced helpers: `lib/setup_python.sh`.
- External utilities used for assertions or setup include `grep`, `file`, `stat`, `mktemp`.

## Control Flow
- loads shared helper libraries before running feature checks; performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; runs the main checks in this order: `cleanup`, `check_for_topology`, `check_no_args`, `check_system_wide`, `check_interval`, `check_event`, `check_per_thread`, `check_per_node`, `check_metric_only`, `check_system_wide_no_aggr`, `check_per_core`, `check_per_cache_instance`; installs trap-based cleanup for normal exits and interrupted runs; creates temporary files or directories and removes them during cleanup.
- Representative skip/failure gates include: `skip_test=0`; `[ $socket_id == -1 ] && skip_test=1`; `if [ $skip_test -ne 1 ]`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; Python scripting support in perf and an available Python interpreter; JSON-capable perf output and parser utilities used by the script; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Reuses local shell libraries so changes in shared helpers can affect this test without edits to this file.
- Produces temporary perf data or textual output that is immediately consumed by `perf report`, `perf script`, `perf stat report`, or grep/awk validators.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path; string-based assertions may be brittle when perf output wording or column layout changes.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`; the strongest signal is round-tripping collected perf data into another perf command and matching expected output.
