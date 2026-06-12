# Research: sources/linux/drivers/hwtracing/coresight/coresight-kunit-tests.c

## Purpose
Provides focused KUnit coverage for CoreSight default sink discovery. The test constructs an artificial topology and asserts that a source resolves to the expected downstream sink rather than to a helper device.

## Important APIs/data structures
Uses `struct coresight_device`, `struct coresight_platform_data`, `struct coresight_connection`, `coresight_add_out_conn()`, and `coresight_find_default_sink()`. `coresight_test_device()` creates minimal managed test devices and platform-data containers.

## Control flow
`test_default_sink()` registers a KUnit device, creates a Source -> ETF -> ETR -> CATU graph, marks the source subtype as bus to avoid CPU default-sink behavior, and adds output connections between each node. It then asserts that `coresight_find_default_sink(src)` returns the ETR sink.

## Dependencies
Depends on KUnit device helpers, KUnit assertions, the public CoreSight type definitions, and private CoreSight declarations from `coresight-priv.h`.

## Integration points
The file registers `coresight_test_suite` via `kunit_test_suites()`. It exercises topology helper behavior without requiring real CoreSight hardware or firmware graph parsing.

## Risks
The test only covers one linear topology and one helper-after-sink case. It does not validate cycles, multiple sink candidates, percpu sink preference, or error paths in connection allocation.

## Test/build signals
Built when the CoreSight KUnit test configuration is enabled. A passing `coresight_test_suite` with `test_default_sink` confirms the expected default-sink selection for this constructed topology.
