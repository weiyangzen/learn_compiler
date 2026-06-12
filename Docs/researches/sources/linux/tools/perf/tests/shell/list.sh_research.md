# Research: sources/linux/tools/perf/tests/shell/list.sh

## Purpose
Validates `perf list --json` by feeding the JSON stream into Python and checking it parses successfully. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "perf list tests".

## Important APIs/Data Structures
- Shell functions: `cleanup`, `trap_cleanup`, `test_list_json`.
- Important shell state includes `shelldir`, `list_output` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `list`.
- Sourced helpers: `lib/setup_python.sh`.
- External utilities used for assertions or setup include `python`, `file`, `mktemp`.

## Control Flow
- loads shared helper libraries before running feature checks; runs the main checks in this order: `cleanup`, `test_list_json`; installs trap-based cleanup for normal exits and interrupted runs; creates temporary files or directories and removes them during cleanup.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; Python scripting support in perf and an available Python interpreter; JSON-capable perf output and parser utilities used by the script; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Reuses local shell libraries so changes in shared helpers can affect this test without edits to this file.
- Produces temporary perf data or textual output that is immediately consumed by `perf report`, `perf script`, `perf stat report`, or grep/awk validators.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path.

## Test/Build Signals
- success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`.
