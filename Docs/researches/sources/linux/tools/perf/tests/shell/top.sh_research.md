# Research: sources/linux/tools/perf/tests/shell/top.sh

## Purpose
Smoke-tests `perf top` in batch-like conditions, including event support and output generation. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "perf top tests (exclusive)".

## Important APIs/Data Structures
- Shell functions: `cleanup`, `trap_cleanup`, `test_basic_perf_top`.
- Important shell state includes `log_file` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `top`, `test`.
- External utilities used for assertions or setup include `grep`, `timeout`, `sleep`, `mktemp`.

## Control Flow
- runs the main checks in this order: `cleanup`, `test_basic_perf_top`; installs trap-based cleanup for normal exits and interrupted runs; creates temporary files or directories and removes them during cleanup.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Produces temporary perf data or textual output that is immediately consumed by `perf report`, `perf script`, `perf stat report`, or grep/awk validators.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path; string-based assertions may be brittle when perf output wording or column layout changes; timing-sensitive workload startup and shutdown can be flaky on slow or heavily loaded systems.

## Test/Build Signals
- success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`.
