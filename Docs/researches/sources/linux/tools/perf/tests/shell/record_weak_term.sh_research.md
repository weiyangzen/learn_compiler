# Research: sources/linux/tools/perf/tests/shell/record_weak_term.sh

## Purpose
Checks weak event term handling in `perf record` by probing an event detail and recording with weak modifiers. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "record weak terms".

## Important APIs/Data Structures
- The file is mostly top-level shell logic rather than a function library; its observable API is the script exit status.
- Important shell state includes `shelldir`, `event` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `list`, `record`.
- Sourced helpers: `lib/setup_python.sh`.
- External utilities used for assertions or setup include `grep`.

## Control Flow
- loads shared helper libraries before running feature checks; performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; executes a short top-level command sequence and relies on `set -e` or explicit status checks.
- Representative skip/failure gates include: `exit 2`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; Python scripting support in perf and an available Python interpreter; JSON-capable perf output and parser utilities used by the script; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Reuses local shell libraries so changes in shared helpers can affect this test without edits to this file.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; string-based assertions may be brittle when perf output wording or column layout changes.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`.
