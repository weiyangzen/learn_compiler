# Research: sources/linux/tools/perf/tests/shell/trace_btf_general.sh

## Purpose
Checks `perf trace` BTF string, buffer, and structure formatting with a temporary perf config. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "perf trace BTF general tests (exclusive)".

## Important APIs/Data Structures
- Shell functions: `check_vmlinux`, `trace_test_string`, `trace_test_buffer`, `trace_test_struct_btf`, `cleanup`, `trap_cleanup`, `trace_config`.
- Important shell state includes `file1`, `file2`, `buffer`, `perf_config_tmp` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `trace`, `config`.
- Sourced helpers: `$(dirname $0)"/lib/probe.sh`.
- External utilities used for assertions or setup include `grep`, `sed`, `sleep`, `mktemp`.

## Control Flow
- loads shared helper libraries before running feature checks; performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; runs the main checks in this order: `cleanup`, `check_vmlinux`, `trace_config`, `trace_test_string`, `trace_test_buffer`, `trace_test_struct_btf`; installs trap-based cleanup for normal exits and interrupted runs; creates temporary files or directories and removes them during cleanup.
- Representative skip/failure gates include: `echo "Skipped due to missing vmlinux BTF"`; `return 2`; `skip_if_no_perf_trace || exit 2`; `check_vmlinux || exit 2`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Reuses local shell libraries so changes in shared helpers can affect this test without edits to this file.
- Produces temporary perf data or textual output that is immediately consumed by `perf report`, `perf script`, `perf stat report`, or grep/awk validators.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path; string-based assertions may be brittle when perf output wording or column layout changes; timing-sensitive workload startup and shutdown can be flaky on slow or heavily loaded systems.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`; the strongest signal is round-tripping collected perf data into another perf command and matching expected output.
