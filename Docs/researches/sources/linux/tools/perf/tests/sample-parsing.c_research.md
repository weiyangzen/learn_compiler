# Research: sources/linux/tools/perf/tests/sample-parsing.c

## Purpose
Round-trip tests perf sample synthesis and parsing for every supported `PERF_SAMPLE_*` bit and selected read-format combinations.

## Important APIs/Data Structures
Key components are `samples_same()`, `do_test()`, and `test__sample_parsing()`. It exercises `perf_event__sample_event_size()`, `perf_event__synthesize_sample()`, `evsel__parse_sample()`, `__evsel__sample_size()`, and perf sample cleanup helpers.

## Control Flow
`do_test()` builds a populated `perf_sample`, synthesizes a `PERF_RECORD_SAMPLE` into an overrun-checked buffer, parses it back, and compares every requested field. The top-level test iterates each sample bit alone, read-format permutations for `PERF_SAMPLE_READ`, and two all-bits combinations excluding the mutually exclusive weight variants.

## Dependencies
Depends on perf event/sample data structures, branch stack definitions, register dumps, endian helpers, and synthetic event support. It is self-contained and does not require live perf_event_open.

## Integration Points
Registered as `Sample parsing`, making it a core guard for perf.data sample record compatibility.

## Risks
The test intentionally fails if `PERF_SAMPLE_MAX` grows beyond the known weight-struct boundary, forcing updates for new sample bits. Endian branch-stack expectations are hard-coded.

## Test/Build Signals
Failures identify the field or sample type that diverged. Passing means synthesized sample layout and parser extraction agree across the covered sample formats.
