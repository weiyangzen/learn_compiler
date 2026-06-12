# Research: sources/linux/tools/perf/tests/perf-time-to-tsc.c

## Purpose
Checks that perf time and hardware TSC conversion preserve event ordering around two generated COMM events.

## Important APIs/Data Structures
Important pieces are `test__tsc_is_supported()`, `test__perf_time_to_tsc()`, `perf_read_tsc_conversion()`, `rdtsc()`, `tsc_to_perf_time()`, `perf_time_to_tsc()`, `parse_event()`, and evlist mmap/read APIs.

## Control Flow
On supported architectures, the test records `cpu-cycles:u` for the current thread with COMM sampling enabled. It changes the thread name to `Test COMM 1`, reads TSC, changes it to `Test COMM 2`, then reads COMM records and parses their sample times. The converted TSC/time for the explicit read must fall between both COMM events.

## Dependencies
Architecture-gated to x86, i386, and arm64. It depends on online CPU maps, thread maps, perf mmap metadata, `prctl(PR_SET_NAME)`, cycle events, and kernel support for TSC conversion.

## Integration Points
Exposed as the `Convert perf time to TSC` suite with separate support and conversion subtests.

## Risks
Hybrid PMUs can create multiple events; the code accounts for this by configuring every evsel. Unsupported kernels, missing `cpu-cycles:u`, or lack of conversion metadata lead to skips.

## Test/Build Signals
The support subtest skips unsupported architectures. The conversion subtest returns `TEST_OK` only when both COMM times are found and both perf-time and TSC order checks pass.
