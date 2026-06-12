# Research: sources/linux/tools/perf/tests/parse-no-sample-id-all.c

## Purpose
Exercises perf event stream parsing when attribute records do not set `sample_id_all`. The regression target is older-kernel data where non-sample records, such as `PERF_RECORD_MMAP`, do not carry trailing sample IDs even when multiple events are selected.

## Important APIs/Data Structures
`process_event()`, `process_events()`, and `test__parse_no_sample_id_all()` are the local test hooks. The important data objects are `union perf_event`, `struct test_attr_event`, `struct perf_record_mmap`, `struct evlist`, and `struct perf_sample`.

## Control Flow
The test fabricates two `PERF_RECORD_HEADER_ATTR` records and one `PERF_RECORD_MMAP` record. Attribute records are fed to `perf_event__process_attr()` to build the evlist, then the mmap record is parsed through `evlist__parse_sample()`. Any user event type, missing evlist, or parse error fails the suite.

## Dependencies
Depends on perf's event, evlist, header, debug, and sample utilities plus Linux perf record type definitions. It does not touch the live kernel or filesystem.

## Integration Points
Registered with `DEFINE_SUITE("Parse with no sample_id_all bit set", parse_no_sample_id_all)`, so it runs as a C perf test suite case and protects sample parser compatibility.

## Risks
The fabricated records are minimal; if parser code starts requiring fields not initialized here, the test may fail for reasons unrelated to `sample_id_all`. It also only covers an mmap non-sample event after attributes.

## Test/Build Signals
Success is return `0`; failures log via `pr_debug()` and return `-1`. Build coverage requires this file to compile into the perf test binary.
