# Research: sources/linux/tools/perf/tests/shell/lib/probe_vfs_getname.sh

## Purpose
Shared probe helper for shell tests that attach a kprobe to `vfs_getname`, verify probe-record support, and clean up the generated probe event. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "Arnaldo Carvalho de Melo <acme@kernel.org>, 2017".

## Important APIs/Data Structures
- Shell functions: `cleanup_probe_vfs_getname`, `add_probe_vfs_getname`, `skip_if_no_debuginfo`, `skip_no_probe_record_support`.
- Important shell state includes `had_vfs_getname` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `probe`, `is`, `check`.
- External utilities used for assertions or setup include `grep`, `sed`, `file`.

## Control Flow
- performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; runs the main checks in this order: `add_probe_vfs_getname`.
- Representative skip/failure gates include: `return 2`; `skip_if_no_debuginfo() {`; `add_probe_vfs_getname -v 2>&1 | grep -E -q "^(Failed to find the path for the kernel|Debuginfo-analysis is not supported)|(file has no debug`; `skip_no_probe_record_support() {`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; kprobe/uprobe support, debuginfo or symbol visibility, and writable tracing probe state; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; string-based assertions may be brittle when perf output wording or column layout changes; probe names and kernel/user symbols can vary across builds, libc versions, or stripped binaries.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`.
