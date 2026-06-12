# Research: sources/linux/tools/perf/tests/shell/test_data_symbol.sh

## Purpose
Checks data-symbol resolution in memory sampling output for architecture-specific memory events. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "Test data symbol (exclusive)".

## Important APIs/Data Structures
- Shell functions: `skip_if_no_mem_event`, `check_result`, `cleanup_files`.
- Important shell state includes `shelldir`, `TEST_PROGRAM`, `PERF_DATA`, `ERR_FILE`, `is_amd` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `mem`, `test`.
- Sourced helpers: `lib/perf_has_symbol.sh`.
- External utilities used for assertions or setup include `grep`, `awk`, `taskset`, `mktemp`.

## Control Flow
- loads shared helper libraries before running feature checks; performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; runs the main checks in this order: `skip_if_no_mem_event`, `check_result`; installs trap-based cleanup for normal exits and interrupted runs; creates temporary files or directories and removes them during cleanup.
- Representative skip/failure gates include: `skip_if_no_mem_event() {`; `return 2`; `skip_if_no_mem_event || exit 2`; `skip_test_missing_symbol workload_datasym_buf1`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Reuses local shell libraries so changes in shared helpers can affect this test without edits to this file.
- Produces temporary perf data or textual output that is immediately consumed by `perf report`, `perf script`, `perf stat report`, or grep/awk validators.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path; string-based assertions may be brittle when perf output wording or column layout changes.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`.
