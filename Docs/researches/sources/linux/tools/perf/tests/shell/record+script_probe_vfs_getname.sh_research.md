# Research: sources/linux/tools/perf/tests/shell/record+script_probe_vfs_getname.sh

## Purpose
Records the shared `vfs_getname` probe and verifies `perf script` reports the expected opened filename. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "Use vfs_getname probe to get syscall args filenames (exclusive)".

## Important APIs/Data Structures
- Shell functions: `record_open_file`, `perf_script_filenames`.
- Important shell state includes `perfdata`, `file` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `test`, `record`, `script`.
- Sourced helpers: `$(dirname "$0")/lib/probe.sh`, `$(dirname "$0")/lib/probe_vfs_getname.sh`.
- External utilities used for assertions or setup include `grep`, `file`, `mktemp`.

## Control Flow
- loads shared helper libraries before running feature checks; performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; runs the main checks in this order: `record_open_file`; creates temporary files or directories and removes them during cleanup.
- Representative skip/failure gates include: `skip_if_no_perf_probe || exit 2`; `[ "$(id -u)" = 0 ] || exit 2`; `skip_no_probe_record_support "probe:vfs_getname*"`; `return 2`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; kprobe/uprobe support, debuginfo or symbol visibility, and writable tracing probe state; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Reuses local shell libraries so changes in shared helpers can affect this test without edits to this file.
- Produces temporary perf data or textual output that is immediately consumed by `perf report`, `perf script`, `perf stat report`, or grep/awk validators.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path; string-based assertions may be brittle when perf output wording or column layout changes; probe names and kernel/user symbols can vary across builds, libc versions, or stripped binaries.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`; the strongest signal is round-tripping collected perf data into another perf command and matching expected output.
