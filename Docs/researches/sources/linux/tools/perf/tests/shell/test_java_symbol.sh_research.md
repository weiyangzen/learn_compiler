# Research: sources/linux/tools/perf/tests/shell/test_java_symbol.sh

## Purpose
Checks Java symbol handling by recording, injecting, and reporting JIT-related symbolized data. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "Test java symbol".

## Important APIs/Data Structures
- Shell functions: `cleanup_files`.
- Important shell state includes `PERF_DATA`, `PERF_INJ_DATA`, `PERF_DIR` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `record`, `inject`, `report`.
- External utilities used for assertions or setup include `grep`, `awk`, `sed`, `mktemp`.

## Control Flow
- performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; defines helpers and is intended to be sourced or executed by a wrapper that calls those helpers; installs trap-based cleanup for normal exits and interrupted runs; creates temporary files or directories and removes them during cleanup.
- Representative skip/failure gates include: `exit 2`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; JSON-capable perf output and parser utilities used by the script; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Produces temporary perf data or textual output that is immediately consumed by `perf report`, `perf script`, `perf stat report`, or grep/awk validators.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path; string-based assertions may be brittle when perf output wording or column layout changes.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`; the strongest signal is round-tripping collected perf data into another perf command and matching expected output.
