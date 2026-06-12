# Research: sources/linux/tools/perf/tests/shell/stat.sh

## Purpose
Broad integration coverage for `perf stat`, including defaults, null events, record/report/script, topdown groups, hybrid PMUs, CPU filters, detailed modes, repeats, and PID attachment. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "perf stat tests".

## Important APIs/Data Structures
- Shell functions: `cleanup`, `trap_cleanup`, `test_default_stat`, `test_null_stat`, `find_offline_cpu`, `test_offline_cpu_stat`, `test_stat_record_report`, `test_stat_record_script`, `test_stat_repeat_weak_groups`, `test_topdown_groups`, `test_topdown_weak_groups`, `test_cputype`, `test_hybrid`, `test_stat_cpu`, `test_stat_no_aggr`, `test_stat_detailed`, `test_stat_repeat`, `test_stat_pid`.
- Important shell state includes `stat_output` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `stat`, `script`.
- External utilities used for assertions or setup include `grep`, `stat`, `sleep`, `mktemp`.

## Control Flow
- performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; runs the main checks in this order: `cleanup`, `test_default_stat`, `test_null_stat`, `test_offline_cpu_stat`, `test_stat_record_report`, `test_stat_record_script`, `test_stat_repeat_weak_groups`, `test_topdown_groups`, `test_topdown_weak_groups`, `test_cputype`, `test_hybrid`, `test_stat_cpu`; installs trap-based cleanup for normal exits and interrupted runs; creates temporary files or directories and removes them during cleanup.
- Representative skip/failure gates include: `echo "stat repeat weak groups test [Skipped event parsing failed]"`; `echo "Topdown event group test [Skipped event parsing failed]"`; `echo "Topdown weak groups test [Skipped event parsing failed]"`; `echo "cputype test [Skipped known PMU not found]"`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Produces temporary perf data or textual output that is immediately consumed by `perf report`, `perf script`, `perf stat report`, or grep/awk validators.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path; string-based assertions may be brittle when perf output wording or column layout changes; timing-sensitive workload startup and shutdown can be flaky on slow or heavily loaded systems.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`; the strongest signal is round-tripping collected perf data into another perf command and matching expected output.
