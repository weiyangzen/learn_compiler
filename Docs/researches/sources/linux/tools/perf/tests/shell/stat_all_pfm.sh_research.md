# Research: sources/linux/tools/perf/tests/shell/stat_all_pfm.sh

## Purpose
Runs `perf stat` over libpfm-provided events to catch parser or event-open regressions. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "perf all libpfm4 events test".

## Important APIs/Data Structures
- The file is mostly top-level shell logic rather than a function library; its observable API is the script exit status.
- Perf subcommands exercised include `all`, `version`, `list`, `stat`, `bench`.
- External utilities used for assertions or setup include `grep`, `stat`.

## Control Flow
- performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; executes a short top-level command sequence and relies on `set -e` or explicit status checks.
- Representative skip/failure gates include: `exit 2`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; string-based assertions may be brittle when perf output wording or column layout changes.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`; the strongest signal is round-tripping collected perf data into another perf command and matching expected output.
