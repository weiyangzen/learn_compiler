# Research: sources/linux/tools/perf/tests/shell/record_lbr.sh

## Purpose
Exercises branch-stack and last-branch-record capture formats, filters, call graphs, and script/report decoding. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "perf record LBR tests (exclusive)".

## Important APIs/Data Structures
- Shell functions: `ParanoidAndNotRoot`, `cleanup`, `trap_cleanup`, `lbr_callgraph_test`, `lbr_test`, `parallel_lbr_test`.
- Important shell state includes `perfdata`, `pid1`, `pid2`, `pid3`, `pid4`, `pid5`, `pid6`, `pid7` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `record`, `test`, `report`.
- External utilities used for assertions or setup include `grep`, `mktemp`.

## Control Flow
- performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; runs the main checks in this order: `cleanup`, `lbr_test`, `lbr_callgraph_test`, `parallel_lbr_test`; installs trap-based cleanup for normal exits and interrupted runs; creates temporary files or directories and removes them during cleanup.
- Representative skip/failure gates include: `exit 2`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; Intel PMU features when the relevant feature check passes; JSON-capable perf output and parser utilities used by the script; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Produces temporary perf data or textual output that is immediately consumed by `perf report`, `perf script`, `perf stat report`, or grep/awk validators.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path; string-based assertions may be brittle when perf output wording or column layout changes; timing-sensitive workload startup and shutdown can be flaky on slow or heavily loaded systems; hardware-specific expectations can fail across PMU generations even when the command is otherwise valid.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`; the strongest signal is round-tripping collected perf data into another perf command and matching expected output.
