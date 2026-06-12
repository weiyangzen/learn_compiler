# Research: sources/linux/tools/perf/tests/shell/stat_bpf_counters_cgrp.sh

## Purpose
Tests BPF counter sharing with cgroup-scoped `perf stat` runs. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "perf stat --bpf-counters --for-each-cgroup test".

## Important APIs/Data Structures
- Shell functions: `check_bpf_counter`, `find_cgroups`, `check_system_wide_counted`.
- Important shell state includes `test_cgroups` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `stat`.
- External utilities used for assertions or setup include `grep`, `stat`, `sleep`.

## Control Flow
- performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; runs the main checks in this order: `check_bpf_counter`, `check_system_wide_counted`.
- Representative skip/failure gates include: `exit 2`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; kernel BPF support and sufficient privileges; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Integrates with cgroup-related perf options and may depend on mounted writable cgroup hierarchies.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; string-based assertions may be brittle when perf output wording or column layout changes; timing-sensitive workload startup and shutdown can be flaky on slow or heavily loaded systems; BPF verifier, privilege, and kernel-version differences can change whether a case fails or skips.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`; the strongest signal is round-tripping collected perf data into another perf command and matching expected output.
