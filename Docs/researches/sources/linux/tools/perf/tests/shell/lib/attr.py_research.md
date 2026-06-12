# Research: sources/linux/tools/perf/tests/shell/lib/attr.py

## Purpose
Implements the Python harness used by `shell/attr.sh` to compare expected perf event attributes against events dumped through `PERF_TEST_ATTR`.

## Important APIs/Data Structures
Defines `Event`, `Test`, and exception classes `Fail`, `Notest`, and `Unsup`. Important helpers include `data_equal`, `parse_version`, `Test.load_events`, `Test.run_cmd`, `Test.resolve_groups`, `Test.compare`, `run_tests`, and CLI options `--test-dir`, `--perf`, `--test`, and `--verbose`.

## Control Flow
`main` parses options and runs every matching expectation file. For each file, `Test` loads `[config]` and `[event*]` sections, checks architecture, auxv, and kernel-version gates, then runs perf with `PERF_TEST_ATTR=<tempdir>`. Generated `event*` files are parsed back into `Event` objects, group file descriptors are resolved to event names, and expected/result event sets are compared in both directions.

## Dependencies
Uses Python `configparser`, `glob`, `platform`, `tempfile`, `logging`, `subprocess`, and `shutil`. It depends on perf honoring `PERF_TEST_ATTR`, on expectation INI files under the attr test directory, and on Linux auxv/kernel metadata for skip gates.

## Integration Points
Invoked by `sources/linux/tools/perf/tests/shell/attr.sh`. It validates perf command attribute construction without needing to read kernel perf events directly, because perf writes the attempted attributes to temporary files.

## Risks
Expectation matching is strict across many `perf_event_attr` fields, so kernel defaults, perf parser changes, or new fields can require updates. `auxv` expressions are evaluated dynamically, so expectation files must be trusted.

## Test/Build Signals
Exit 0 means all applicable attr tests matched. `Unsup` and `Notest` cases are logged as unsupported/skipped and do not fail the run; `Fail` prints `FAILED ...` and exits nonzero.
