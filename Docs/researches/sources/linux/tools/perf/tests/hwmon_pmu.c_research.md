# Research: sources/linux/tools/perf/tests/hwmon_pmu.c

## Purpose
This file tests perf's hwmon PMU support. It validates hwmon filename parsing and verifies that synthetic hwmon sysfs data can be converted into parseable perf events by event name, alias, and explicit PMU prefix.

## Important APIs/data structures
Key data includes `struct test_event`, `union hwmon_pmu_event_key`, and the filename parse table in `test__parse_hwmon_filename()`. Important APIs are `parse_hwmon_filename()`, `perf_pmus__add_test_hwmon_pmu()`, `parse_events()`, `evlist__new()`, and `evlist__for_each_entry()`.

## Control flow
`test_pmu_get()` creates a temporary `/tmp/perf-hwmon-pmu-test-*` directory with a `hwmon1234` subdirectory, writes a `name` file and `temp*_label/input` files, then registers a test hwmon PMU. `do_test()` parses either a bare event/alias or `hwmon_a_test_hwmon_pmu/<event>/`, finds the resulting hwmon evsel, and checks its config key. `test__hwmon_pmu()` runs both events with names and aliases, then cleans up. A separate parse-only subtest checks valid and invalid hwmon filenames.

## Dependencies
The test depends on filesystem calls, perf PMU registration/deletion, hwmon PMU parser code, event parsing, and temporary-directory cleanup. It invokes `system("rm -fr ...")` for cleanup.

## Integration points
The suite `suite__hwmon_pmu` contains three cases: filename grammar, parsing without PMU name, and parsing with PMU name. It covers the path that exposes `/sys/class/hwmon` style sensors as perf PMU events.

## Risks
Cleanup calls `test_pmu_put(dir, hwm)` even in one error path where `hwm` can be `NULL`, so behavior depends on that path not being reached or deletion tolerating it. Event aliases depend on label normalization from `test hwmon eventN` to `temp_test_hwmon_eventN`.

## Test/build signals
Success means filename components map to expected type/number/item/alarm fields and parsed hwmon evsels have the expected `attr.config`. Failures often indicate parser grammar changes, PMU registration issues, or temporary filesystem errors.
