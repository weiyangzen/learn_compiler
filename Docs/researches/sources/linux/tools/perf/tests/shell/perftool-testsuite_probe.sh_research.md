# Research: sources/linux/tools/perf/tests/shell/perftool-testsuite_probe.sh

## Purpose
Wrapper that enters the base probe testsuite and runs the probe-oriented shell cases through `test_task.sh`. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "perftool-testsuite_probe (exclusive)".

## Important APIs/Data Structures
- The file is mostly top-level shell logic rather than a function library; its observable API is the script exit status.
- Important shell state includes `status`, `PERFSUITE_RUN_DIR` for temporary files, workload names, feature flags, or accumulated error status.
- External utilities used for assertions or setup include `mktemp`.

## Control Flow
- performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; executes a short top-level command sequence and relies on `set -e` or explicit status checks; creates temporary files or directories and removes them during cleanup.
- Representative skip/failure gates include: `[ "$(id -u)" = 0 ] || exit 2`; `test -d "$(dirname "$0")/base_probe" || exit 2`; `cd "$(dirname "$0")/base_probe" || exit 2`.

## Dependencies
- kprobe/uprobe support, debuginfo or symbol visibility, and writable tracing probe state; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Produces temporary perf data or textual output that is immediately consumed by `perf report`, `perf script`, `perf stat report`, or grep/awk validators.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path; probe names and kernel/user symbols can vary across builds, libc versions, or stripped binaries.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`.
