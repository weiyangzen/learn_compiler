# Research: sources/linux/tools/perf/tests/shell/record+zstd_comp_decomp.sh

## Purpose
Checks that zstd-compressed perf data can be recorded, reported, and inspected with compressed-stat metadata. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "Zstd perf.data compression/decompression".

## Important APIs/Data Structures
- Shell functions: `skip_if_no_z_record`, `collect_z_record`, `check_compressed_stats`, `check_compressed_output`.
- Important shell state includes `trace_file`, `perf_tool` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `skip_if_no_z_record`.
- External utilities used for assertions or setup include `grep`, `file`, `dd`, `mktemp`.

## Control Flow
- performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; runs the main checks in this order: `skip_if_no_z_record`, `collect_z_record`; creates temporary files or directories and removes them during cleanup.
- Representative skip/failure gates include: `skip_if_no_z_record() {`; `skip_if_no_z_record || exit 2`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Produces temporary perf data or textual output that is immediately consumed by `perf report`, `perf script`, `perf stat report`, or grep/awk validators.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path; string-based assertions may be brittle when perf output wording or column layout changes.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`.
