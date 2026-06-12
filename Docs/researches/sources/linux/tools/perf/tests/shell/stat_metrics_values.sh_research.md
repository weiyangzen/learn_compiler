# Research: sources/linux/tools/perf/tests/shell/stat_metrics_values.sh

## Purpose
Sanity-checks selected metric values emitted by `perf stat` for known workloads. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "perf metrics value validation".

## Important APIs/Data Structures
- The file is mostly top-level shell logic rather than a function library; its observable API is the script exit status.
- Important shell state includes `shelldir`, `pythonvalidator`, `rulefile`, `tmpdir`, `workload` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `metrics`, `bench`.
- Sourced helpers: `lib/setup_python.sh`.
- External utilities used for assertions or setup include `grep`, `python`, `file`, `mktemp`.

## Control Flow
- loads shared helper libraries before running feature checks; performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; executes a short top-level command sequence and relies on `set -e` or explicit status checks; creates temporary files or directories and removes them during cleanup.
- Representative skip/failure gates include: `grep -q GenuineIntel /proc/cpuinfo || { echo Skipping non-Intel; exit 2; }`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; Python scripting support in perf and an available Python interpreter; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Reuses local shell libraries so changes in shared helpers can affect this test without edits to this file.
- Produces temporary perf data or textual output that is immediately consumed by `perf report`, `perf script`, `perf stat report`, or grep/awk validators.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path; string-based assertions may be brittle when perf output wording or column layout changes.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`.
