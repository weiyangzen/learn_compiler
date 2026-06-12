# Research: sources/linux/tools/perf/tests/shell/record_offcpu.sh

## Purpose
Tests `perf record --off-cpu` privilege checks, basic capture, child workload handling, and threshold behavior. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "perf record offcpu profiling tests (exclusive)".

## Important APIs/Data Structures
- Shell functions: `cleanup`, `trap_cleanup`, `test_offcpu_priv`, `test_offcpu_basic`, `test_offcpu_child`, `test_offcpu_above_thresh`, `test_offcpu_below_thresh`.
- Important shell state includes `perfdata`, `ts`, `dummy_timestamp`, `test_above_thresh`, `test_below_thresh` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `record`, `script`, `version`, `evlist`, `report`, `bench`, `should`.
- External utilities used for assertions or setup include `grep`, `awk`, `sleep`, `mktemp`.

## Control Flow
- performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; runs the main checks in this order: `cleanup`, `test_offcpu_priv`, `test_offcpu_basic`, `test_offcpu_child`, `test_offcpu_above_thresh`, `test_offcpu_below_thresh`; installs trap-based cleanup for normal exits and interrupted runs; creates temporary files or directories and removes them during cleanup.
- Representative skip/failure gates include: `echo "off-cpu test [Skipped permission]"`; `echo "off-cpu test [Skipped missing BPF support]"`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Produces temporary perf data or textual output that is immediately consumed by `perf report`, `perf script`, `perf stat report`, or grep/awk validators.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path; string-based assertions may be brittle when perf output wording or column layout changes; timing-sensitive workload startup and shutdown can be flaky on slow or heavily loaded systems.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`; the strongest signal is round-tripping collected perf data into another perf command and matching expected output.
