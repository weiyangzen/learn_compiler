# Research: sources/linux/tools/perf/tests/shell/evlist.sh

## Purpose
Tests `perf evlist` output for simple, grouped, and verbose event configurations.

## Important APIs/Data Structures
Uses temporary perf data, `perf record`, `perf evlist -i`, `perf evlist -g`, and `perf evlist -v`.

## Control Flow
Records `cpu-clock` and checks evlist output, records grouped `{cpu-clock,task-clock}` around `noploop` and checks grouped display, then records `cycles` and checks verbose output contains `config:`.

## Dependencies
Requires perf record permissions and availability of selected events/workload.

## Integration Points
Validates that perf.data event metadata is readable and formatted by evlist.

## Risks
Grouped recording may fail on some systems and is treated as skipped for that subcase, not a hard failure.

## Test/Build Signals
Exit code is accumulated `err`; success is 0, failures set 1.
