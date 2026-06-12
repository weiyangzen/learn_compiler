# Research: sources/linux/tools/perf/tests/shell/test_task_analyzer.sh

## Purpose
Exercises the task-analyzer Python script across reports, time units, filters, summaries, and CSV modes. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "perf script task-analyzer tests (exclusive)".

## Important APIs/Data Structures
- Shell functions: `cleanup`, `trap_cleanup`, `report`, `check_exec_0`, `find_str_or_fail`, `skip_no_probe_record_support`, `prepare_perf_data`, `test_basic`, `test_ns_rename`, `test_ms_filtertasks_highlight`, `test_extended_times_timelimit_limittasks`, `test_summary`, `test_summaryextended`, `test_summaryonly`, `test_extended_times_summary_ns`, `test_csv`, `test_csv_extended_times`, `test_csvsummary`, `test_csvsummary_extended`.
- Important shell state includes `tmpdir`, `perfdata`, `csv`, `csvsummary`, `perfdir` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `script`, `is`, `check`, `record`, `data`.
- External utilities used for assertions or setup include `grep`, `python`, `file`, `sleep`, `mktemp`.

## Control Flow
- performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; runs the main checks in this order: `cleanup`, `report`, `check_exec_0`, `skip_no_probe_record_support`, `prepare_perf_data`, `test_basic`, `test_ns_rename`, `test_ms_filtertasks_highlight`, `test_extended_times_timelimit_limittasks`, `test_summary`, `test_summaryextended`, `test_summaryonly`; installs trap-based cleanup for normal exits and interrupted runs; creates temporary files or directories and removes them during cleanup.
- Representative skip/failure gates include: `skip_no_probe_record_support() {`; `return 2`; `skip_no_probe_record_support`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; kernel BPF support and sufficient privileges; Python scripting support in perf and an available Python interpreter; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Produces temporary perf data or textual output that is immediately consumed by `perf report`, `perf script`, `perf stat report`, or grep/awk validators.
- Connects shell coverage to scripts under `tools/perf/scripts` rather than only the core perf binary.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path; string-based assertions may be brittle when perf output wording or column layout changes; timing-sensitive workload startup and shutdown can be flaky on slow or heavily loaded systems; BPF verifier, privilege, and kernel-version differences can change whether a case fails or skips.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`; the strongest signal is round-tripping collected perf data into another perf command and matching expected output.
