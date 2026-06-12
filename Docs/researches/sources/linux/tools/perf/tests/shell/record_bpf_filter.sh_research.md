# Research: sources/linux/tools/perf/tests/shell/record_bpf_filter.sh

## Purpose
Validates `perf record --filter` with kernel BPF filters, event groups, multi-event filters, cgroup filters, and privilege handling. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "perf record sample filtering (by BPF) tests".

## Important APIs/Data Structures
- Shell functions: `cleanup`, `trap_cleanup`, `test_bpf_filter_priv`, `test_bpf_filter_basic`, `test_bpf_filter_fail`, `test_bpf_filter_group`, `test_bpf_filter_multi`, `test_bpf_filter_cgroup`.
- Important shell state includes `perfdata` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `record`, `script`, `report`.
- External utilities used for assertions or setup include `grep`, `awk`, `mktemp`.

## Control Flow
- performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; runs the main checks in this order: `cleanup`, `test_bpf_filter_priv`, `test_bpf_filter_basic`, `test_bpf_filter_fail`, `test_bpf_filter_group`, `test_bpf_filter_multi`, `test_bpf_filter_cgroup`; installs trap-based cleanup for normal exits and interrupted runs; creates temporary files or directories and removes them during cleanup.
- Representative skip/failure gates include: `echo "bpf-filter test [Skipped permission]"`; `echo "bpf-filter test [Skipped missing BPF support]"`; `echo "Basic bpf-filter test [Skipped unsupported kernel]"`; `echo "Cgroup bpf-filter test [Skipped cgroup not supported]"`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; kernel BPF support and sufficient privileges; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Produces temporary perf data or textual output that is immediately consumed by `perf report`, `perf script`, `perf stat report`, or grep/awk validators.
- Integrates with cgroup-related perf options and may depend on mounted writable cgroup hierarchies.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path; string-based assertions may be brittle when perf output wording or column layout changes; BPF verifier, privilege, and kernel-version differences can change whether a case fails or skips.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`; the strongest signal is round-tripping collected perf data into another perf command and matching expected output.
