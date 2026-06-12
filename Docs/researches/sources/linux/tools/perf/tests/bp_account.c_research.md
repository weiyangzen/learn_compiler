# Research: sources/linux/tools/perf/tests/bp_account.c

## Purpose
This test checks hardware breakpoint/watchpoint slot accounting when a watchpoint is modified into an execute breakpoint.

## Important APIs and Data Structures
`__event` builds `perf_event_attr` for `PERF_TYPE_BREAKPOINT`. `wp_event` and `bp_event` specialize watchpoint and breakpoint creation. Detection helpers count available slots, test `PERF_EVENT_IOC_MODIFY_ATTRIBUTES`, and determine whether breakpoints and watchpoints share slots.

## Control flow
`test__bp_accounting` skips unsupported architectures, detects capabilities, and skips if required support is absent. `bp_accounting` opens all watchpoints, modifies one fd to an execute breakpoint, optionally opens another watchpoint if slots are not shared, then closes all fds.

## Dependencies
It depends on Linux hardware breakpoint perf_event support, `sys_perf_event_open`, `linux/hw_breakpoint.h`, ioctl support, and architecture-specific `default_breakpoint_len`.

## Integration points
Registered as `DEFINE_SUITE("Breakpoint accounting", bp_accounting)` and included in generic perf tests.

## Risks
Hardware slot availability and sharing are architecture dependent. The test is disabled on PowerPC and s390x. System perf permissions can produce failure or skip behavior.

## Test and Build Signals
Runtime signal is `perf test "Breakpoint accounting"` returning `Ok` or `Skip` when unsupported.
