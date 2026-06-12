# Research: sources/linux/tools/perf/arch/x86/tests/hybrid.c

## Purpose
- Tests x86 hybrid PMU event parsing, grouping, modifiers, raw events, cache aliases, and PMU config fields.

## Important APIs/Data Structures
- `test__hybrid()` is the perf test entry point and skips non-hybrid systems with one core PMU.
- `struct evlist_test` pairs an event string with a validator callback.
- `test_event()` parses one event string and runs its checker.
- Checker helpers validate event type, PMU type bits, config fields, group leaders, and exclude modifiers.

## Control Flow
- The entry point checks PMU topology and then iterates the static `test__hybrid_events` array.
- Each event creates a fresh evlist, calls `parse_events()`, prints parser diagnostics on failure, and validates the resulting evsels.
- Result combination preserves failures, propagates skips, and otherwise returns the latest status.

## Dependencies
- Depends on x86 hybrid PMU discovery, event parser behavior, `PERF_PMU_TYPE_SHIFT`, and hardware/raw/cache event constants.
- Uses perf evlist/evsel helpers and parser error reporting.

## Integration Points
- Registered in the x86 architecture test suite as `x86 hybrid`.
- Covers parser behavior for event strings users pass to perf on hybrid Intel systems.

## Risks
- The test names assume PMUs named with prefixes such as `cpu_core` and discovered hybrid core PMUs.
- Parser error text is used to distinguish trace-event access skips in one path.
- Changes in hybrid encoding layout would require checker updates.

## Test/Build Signals
- Build signal is successful x86 perf test compilation.
- Runtime pass is `TEST_OK`; systems with only one core PMU return `TEST_SKIP`.
- Debug output shows each numbered event string and any validation failure.
