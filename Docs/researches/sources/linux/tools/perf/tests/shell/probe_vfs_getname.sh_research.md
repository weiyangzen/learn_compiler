# Research: sources/linux/tools/perf/tests/shell/probe_vfs_getname.sh

## Purpose
Smoke test for adding and listing the shared `vfs_getname` probe. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "Add vfs_getname probe to get syscall args filenames (exclusive)".

## Important APIs/Data Structures
- The file is mostly top-level shell logic rather than a function library; its observable API is the script exit status.
- Sourced helpers: `$(dirname $0)"/lib/probe.sh`, `$(dirname $0)"/lib/probe_vfs_getname.sh`.

## Control Flow
- loads shared helper libraries before running feature checks; performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; executes a short top-level command sequence and relies on `set -e` or explicit status checks.
- Representative skip/failure gates include: `skip_if_no_perf_probe || exit 2`; `[ "$(id -u)" = 0 ] || exit 2`; `skip_if_no_debuginfo`.

## Dependencies
- kprobe/uprobe support, debuginfo or symbol visibility, and writable tracing probe state.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Reuses local shell libraries so changes in shared helpers can affect this test without edits to this file.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; probe names and kernel/user symbols can vary across builds, libc versions, or stripped binaries.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`.
