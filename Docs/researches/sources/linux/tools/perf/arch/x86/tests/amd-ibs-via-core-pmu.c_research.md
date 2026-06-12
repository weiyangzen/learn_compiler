# Research: sources/linux/tools/perf/arch/x86/tests/amd-ibs-via-core-pmu.c

## Purpose
- Tests that AMD IBS precise events can be opened through core PMU event encodings only for valid IBS-capable configurations.

## Important APIs/Data Structures
- `test__amd_ibs_via_core_pmu()` is the perf test entry point.
- `event_open()` constructs a precise `perf_event_attr` with IP and TID sampling.
- `sub_tests[]` lists expected-valid and expected-invalid hardware/raw config combinations.

## Control Flow
- The test skips when the `ibs_op` PMU is absent.
- It opens each configured event with `precise_ip = 1`, compares the fd result with the expected validity, logs pass/fail, and closes successful fds.

## Dependencies
- Depends on x86 AMD IBS support, perf PMU discovery, and the `perf_event_open` syscall wrapper.
- Uses Linux perf event constants for hardware and raw event types.

## Integration Points
- Registered in the x86 architecture test suite.
- Validates the kernel/core PMU path that routes selected precise events to IBS.

## Risks
- Expected validity is tied to current AMD IBS event routing semantics.
- Permission or perf_event_paranoid settings can make valid events fail to open and look like regressions.

## Test/Build Signals
- Build signal is successful x86 perf test compilation.
- Runtime signal is `TEST_OK` after all expected-valid events open and expected-invalid events fail.
