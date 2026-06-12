# Research: sources/linux/tools/perf/tests/evsel-roundtrip-name.c

## Purpose
This test verifies that event names generated or listed by evsel parse back into evsels whose names round-trip unchanged.

## Important APIs and Data Structures
It uses `evsel__hw_names`, `evsel__sw_names`, `__evsel__hw_cache_type_op_res_name`, `evsel__is_cache_op_valid`, `parse_event`, `evsel__name_is`, and evlist iteration.

## Control flow
Hardware and software name arrays are parsed and checked by `perf_evsel__name_array_test`. Cache events are generated across valid type/op/result combinations, parsed when supported, and each resulting evsel name is compared to the generated name.

## Dependencies
It depends on parse-events support, PMU support for some cache events, and evsel naming helpers.

## Integration points
Registered as `DEFINE_SUITE("Roundtrip evsel->name", perf_evsel__roundtrip_name_test)`.

## Risks
Unsupported cache events are skipped after parse failure, so coverage varies by PMU. Exact naming is the tested ABI and can be affected by aliases.

## Test and Build Signals
Runtime signal is `perf test "Roundtrip evsel->name"` returning `Ok`.
