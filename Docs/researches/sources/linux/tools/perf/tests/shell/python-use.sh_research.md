# Research: sources/linux/tools/perf/tests/shell/python-use.sh

## Purpose
Checks that `perf script -g python` emits a Python handler script and that the generated script can be consumed by the configured Python runtime. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "'import perf' in python".

## Important APIs/Data Structures
- The file is mostly top-level shell logic rather than a function library; its observable API is the script exit status.
- Important shell state includes `shelldir`, `MODULE_DIR` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `print`.
- Sourced helpers: `lib/setup_python.sh`.
- External utilities used for assertions or setup include `grep`, `python`.

## Control Flow
- loads shared helper libraries before running feature checks; executes a short top-level command sequence and relies on `set -e` or explicit status checks.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; Python scripting support in perf and an available Python interpreter; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Reuses local shell libraries so changes in shared helpers can affect this test without edits to this file.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; string-based assertions may be brittle when perf output wording or column layout changes.

## Test/Build Signals
- success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`.
