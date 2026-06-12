# Research: sources/linux/tools/perf/tests/shell/record.sh

## Purpose
Broad integration test for `perf record` modes including per-thread, system-wide, workload, branch counters, cgroups, namespaces, build-id behavior, and threaded recording. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "perf record tests (exclusive)".

## Important APIs/Data Structures
- Shell functions: `cleanup`, `trap_cleanup`, `test_per_thread`, `test_register_capture`, `test_system_wide`, `test_workload`, `test_branch_counter`, `test_cgroup`, `test_uid`, `test_leader_sampling`, `test_topdown_leader_sampling`, `test_precise_max`, `test_callgraph`, `test_ratio_to_prev`.
- Important shell state includes `shelldir`, `testsym`, `testsym2`, `perfdata`, `script_output`, `testprog`, `cpu_pmu_dir`, `br_cntr_file`, `br_cntr_output`, `br_cntr_script_output`, `default_fd_limit`, `min_fd_limit` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `record`, `test`, `report`, `list`, `script`, `stat`.
- Sourced helpers: `lib/waiting.sh`, `lib/perf_has_symbol.sh`.
- External utilities used for assertions or setup include `grep`, `awk`, `file`, `stat`, `sleep`, `mktemp`.

## Control Flow
- loads shared helper libraries before running feature checks; performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; runs the main checks in this order: `cleanup`, `test_per_thread`, `test_register_capture`, `test_system_wide`, `test_workload`, `test_branch_counter`, `test_cgroup`, `test_uid`, `test_leader_sampling`, `test_topdown_leader_sampling`, `test_precise_max`, `test_callgraph`; installs trap-based cleanup for normal exits and interrupted runs; creates temporary files or directories and removes them during cleanup.
- Representative skip/failure gates include: `skip_test_missing_symbol ${testsym}`; `skip_test_missing_symbol ${testsym2}`; `echo "Per-thread record [Skipped event not supported]"`; `echo "Register capture test [Skipped missing event]"`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; JSON-capable perf output and parser utilities used by the script; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Reuses local shell libraries so changes in shared helpers can affect this test without edits to this file.
- Produces temporary perf data or textual output that is immediately consumed by `perf report`, `perf script`, `perf stat report`, or grep/awk validators.
- Integrates with cgroup-related perf options and may depend on mounted writable cgroup hierarchies.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path; string-based assertions may be brittle when perf output wording or column layout changes; timing-sensitive workload startup and shutdown can be flaky on slow or heavily loaded systems.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`; the strongest signal is round-tripping collected perf data into another perf command and matching expected output.
