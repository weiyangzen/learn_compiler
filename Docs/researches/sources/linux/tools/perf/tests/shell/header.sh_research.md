# Research: sources/linux/tools/perf/tests/shell/header.sh

## Purpose
Checks that perf report header-only output includes expected metadata for file and pipe inputs.

## Important APIs/Data Structures
Uses `perf record`, `perf report --header-only -I`, `perf test -w noploop`, and expected field regex list in `check_header_output`.

## Control Flow
`test_file` records to a temporary file and checks header output. `test_pipe` pipes `perf record -o -` directly into `perf report -i -` and checks the same fields.

## Dependencies
Requires perf record/report and the `noploop` workload.

## Integration Points
Validates perf data header metadata serialization/deserialization across file and pipe modes.

## Risks
Field names are user-visible strings; formatting changes can require updates.

## Test/Build Signals
Missing fields set `err=1`; final exit is `err`.
