# Research: sources/linux/tools/perf/tests/shell/trace_btf_enum.sh

## Purpose
Checks `perf trace` BTF enum formatting for syscall and non-syscall tracepoints. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "perf trace enum augmentation tests".

## Important APIs/Data Structures
- Shell functions: `check_vmlinux`, `check_permissions`, `trace_landlock`, `trace_non_syscall`.
- Important shell state includes `syscall`, `non_syscall`, `TESTPROG` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `trace`, `test`.
- Sourced helpers: `$(dirname $0)"/lib/probe.sh`.
- External utilities used for assertions or setup include `grep`.

## Control Flow
- loads shared helper libraries before running feature checks; performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; runs the main checks in this order: `check_vmlinux`, `check_permissions`, `trace_landlock`, `trace_non_syscall`.
- Representative skip/failure gates include: `skip_if_no_perf_trace || exit 2`; `[ "$(id -u)" = 0 ] || exit 2`; `echo "trace+enum test [Skipped missing vmlinux BTF support]"`; `echo "trace+enum test [Skipped permissions]"`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Reuses local shell libraries so changes in shared helpers can affect this test without edits to this file.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; string-based assertions may be brittle when perf output wording or column layout changes.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`; the strongest signal is round-tripping collected perf data into another perf command and matching expected output.
