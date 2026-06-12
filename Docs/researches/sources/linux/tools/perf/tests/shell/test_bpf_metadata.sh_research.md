# Research: sources/linux/tools/perf/tests/shell/test_bpf_metadata.sh

## Purpose
Checks that BPF program metadata is captured in perf data and appears through script or report output. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "BPF metadata collection test".

## Important APIs/Data Structures
- Shell functions: `cleanup`, `trap_cleanup`, `test_bpf_metadata`.
- Important shell state includes `perfdata` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `check`, `record`, `version`, `script`.
- External utilities used for assertions or setup include `grep`, `awk`, `sleep`, `mktemp`.

## Control Flow
- runs the main checks in this order: `cleanup`, `test_bpf_metadata`; installs trap-based cleanup for normal exits and interrupted runs; creates temporary files or directories and removes them during cleanup.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; kernel BPF support and sufficient privileges; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Produces temporary perf data or textual output that is immediately consumed by `perf report`, `perf script`, `perf stat report`, or grep/awk validators.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path; string-based assertions may be brittle when perf output wording or column layout changes; timing-sensitive workload startup and shutdown can be flaky on slow or heavily loaded systems; BPF verifier, privilege, and kernel-version differences can change whether a case fails or skips.

## Test/Build Signals
- success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`; the strongest signal is round-tripping collected perf data into another perf command and matching expected output.
