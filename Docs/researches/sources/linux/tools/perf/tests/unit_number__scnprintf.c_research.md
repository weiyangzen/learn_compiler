# Research: sources/linux/tools/perf/tests/unit_number__scnprintf.c

## Purpose
This file provides a small unit test for `unit_number__scnprintf()`, validating that byte counts are formatted with the expected binary unit suffixes.

## Important APIs/data structures
The only local data structure is an inline table of `u64 n` values and expected strings. It calls `unit_number__scnprintf(buf, sizeof(buf), n)` and compares the output with `strcmp()`. Debug output uses `pr_debug()`, and test status values come from the perf test framework.

## Control flow
`test__unit_number__scnprint()` iterates until a sentinel entry with `str == NULL`. For each case it formats the numeric input into a fixed buffer, logs the comparison, and immediately fails if the formatted string differs from the expected value. If all entries match, it returns `TEST_OK`.

## Dependencies
The test depends on `units.h` for the formatter and on perf's `tests.h` and `debug.h`. It uses standard integer formatting macros from `<inttypes.h>`.

## Integration points
`DEFINE_SUITE("unit_number__scnprintf", unit_number__scnprint)` registers the test. The covered formatter is used elsewhere in perf when displaying sizes or counters in compact human-readable units.

## Risks
The test covers only exact powers and simple multiples: bytes, KiB, MiB, GiB, and zero. It does not cover rounding, buffer truncation, very large values, or non-power-of-two boundaries.

## Test/build signals
Build success confirms the formatter prototype and perf test macros are visible. Runtime success means the formatter emits `1B`, `10K`, `20M`, `30G`, and `0B` exactly for the listed inputs.
