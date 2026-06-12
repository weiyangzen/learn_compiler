# Research: sources/linux/tools/perf/tests/wp.c

## Purpose
This file implements the `Watchpoint` perf test suite. It opens hardware breakpoint perf events on test variables and verifies read-only, write-only, read/write, and modified watchpoint behavior.

## Important APIs/data structures
Key objects are `struct perf_event_attr`, static volatile watchpoint targets `data1` and `data2`, and the `wp_tests` test-case array. Helper APIs are `wp_read()`, `get__perf_event_attr()`, and `__event()`, which wraps `sys_perf_event_open()` for `PERF_TYPE_BREAKPOINT` events. `WP_TEST_ASSERT_VAL` reads the event count and checks it against an expected value.

## Control flow
Each subtest opens a breakpoint event with the desired `HW_BREAKPOINT_*` type, performs reads or writes against the watched storage, and checks the resulting count. `test__wp_modify()` first watches `data1`, then uses `ioctl(PERF_EVENT_IOC_MODIFY_ATTRIBUTES)` to retarget a disabled event to two bytes of `data2`, verifies disabled writes are not counted, enables the event, and checks that only writes inside the watched range count.

## Dependencies
The suite depends on Linux perf events, hardware breakpoint support, `perf_event_open`, `PERF_EVENT_IOC_MODIFY_ATTRIBUTES`, close-on-exec helper support, architecture-specific breakpoint length constraints, and standard `read()`, `close()`, and `ioctl()`.

## Integration points
`suite__wp` exposes four test cases to perf's test runner. The suite validates both kernel breakpoint event accounting and perf's low-level event-open wrapper.

## Risks
Hardware and architecture support vary. s390x skips all implemented paths, and x86 skips read-only watchpoints in this test. Missing kernel support for modifying watchpoint attributes is reported as a skip. The tests assume precise event counts for simple volatile accesses, which can vary if compiler or hardware behavior changes.

## Test/build signals
Build success confirms perf event and hardware breakpoint headers are available. Runtime pass means all supported watchpoint counts match expectations; `-ENODEV` or missing modify support yields test skips with skip reasons.
