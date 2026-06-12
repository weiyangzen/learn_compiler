# Research: sources/linux/tools/perf/tests/shell/test_intel_pt.sh

## Purpose
Large Intel PT integration suite covering sideband, per-thread, CPU-wide, snapshot, event tracing, JIT dump, branch limits, and decoding behavior. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "Miscellaneous Intel PT testing (exclusive)".

## Important APIs/Data Structures
- Shell functions: `cleanup`, `trap_cleanup`, `perf_record_no_decode`, `perf_record_no_bpf`, `can_cpu_wide`, `test_system_wide_side_band`, `can_kernel`, `test_per_thread`, `test_jitdump`, `test_packet_filter`, `test_disable_branch`, `test_time_cyc`, `test_sample`, `test_kernel_trace`, `test_virtual_lbr`, `test_power_event`, `test_no_tnt`, `test_event_trace`, `test_pipe`, `test_pause_resume`.
- Important shell state includes `shelldir`, `skip_cnt`, `ok_cnt`, `err_cnt`, `temp_dir`, `tmpfile`, `perfdatafile`, `outfile`, `errfile`, `workload`, `awkscript`, `jitdump_workload` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `list`, `record`, `script`, `check`, `tool`, `inject`, `version`, `report`.
- Sourced helpers: `lib/waiting.sh`.
- External utilities used for assertions or setup include `grep`, `awk`, `python`, `file`, `taskset`, `mktemp`, `cc`.

## Control Flow
- loads shared helper libraries before running feature checks; performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; runs the main checks in this order: `cleanup`, `can_cpu_wide`, `perf_record_no_decode`, `can_kernel`, `perf_record_no_bpf`, `test_system_wide_side_band`, `test_per_thread`, `test_jitdump`, `test_packet_filter`, `test_disable_branch`, `test_time_cyc`, `test_sample`; installs trap-based cleanup for normal exits and interrupted runs; creates temporary files or directories and removes them during cleanup.
- Representative skip/failure gates include: `perf list pmu | grep -q 'intel_pt//' || exit 2`; `skip_cnt=0`; `return 2`; `echo "SKIP: no kernel tracing"`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; Intel PMU features when the relevant feature check passes; Python scripting support in perf and an available Python interpreter; JSON-capable perf output and parser utilities used by the script; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Reuses local shell libraries so changes in shared helpers can affect this test without edits to this file.
- Produces temporary perf data or textual output that is immediately consumed by `perf report`, `perf script`, `perf stat report`, or grep/awk validators.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path; string-based assertions may be brittle when perf output wording or column layout changes; timing-sensitive workload startup and shutdown can be flaky on slow or heavily loaded systems; hardware-specific expectations can fail across PMU generations even when the command is otherwise valid.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`; some coverage depends on compiling a temporary helper program; the strongest signal is round-tripping collected perf data into another perf command and matching expected output.
