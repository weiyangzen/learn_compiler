# Research: sources/linux/tools/perf/tests/shell/script_dlfilter.sh

## Purpose
Builds a minimal dlfilter and verifies `perf script --dlfilter` receives and filters sample data correctly. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "perf script --dlfilter tests".

## Important APIs/Data Structures
- Shell functions: `cleanup`, `trap_cleanup`, `test_dlfilter`.
- Important shell state includes `shelldir`, `perfdata`, `dlfilter_c`, `dlfilter_so` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `script`, `record`, `test`.
- Sourced helpers: `lib/setup_python.sh`.
- External utilities used for assertions or setup include `grep`, `file`, `mktemp`, `cc`, `gcc`.

## Control Flow
- loads shared helper libraries before running feature checks; performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; runs the main checks in this order: `cleanup`, `test_dlfilter`; installs trap-based cleanup for normal exits and interrupted runs; creates temporary files or directories and removes them during cleanup.
- Representative skip/failure gates include: `exit 2`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; Python scripting support in perf and an available Python interpreter; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Reuses local shell libraries so changes in shared helpers can affect this test without edits to this file.
- Produces temporary perf data or textual output that is immediately consumed by `perf report`, `perf script`, `perf stat report`, or grep/awk validators.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path; string-based assertions may be brittle when perf output wording or column layout changes.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`; some coverage depends on compiling a temporary helper program; the strongest signal is round-tripping collected perf data into another perf command and matching expected output.
