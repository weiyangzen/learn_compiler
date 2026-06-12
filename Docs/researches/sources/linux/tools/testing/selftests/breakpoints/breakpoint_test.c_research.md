# Research: sources/linux/tools/testing/selftests/breakpoints/breakpoint_test.c

## Purpose
This x86-oriented selftest validates hardware instruction breakpoints and watchpoints through `perf_event_open`. It installs breakpoint/watchpoint events, triggers reads/writes/calls, and checks that the expected traps arrive.

## Important APIs/data structures
- Constants define counts for instruction breakpoints and watchpoints.
- Uses `perf_event_attr` with breakpoint type, length, address, disabled/inherit settings, and `PERF_TYPE_BREAKPOINT`.
- Local helpers include `set_breakpoint_addr`, `toggle_breakpoint`, `check_trapped`, `write_var`, `read_var`, `trigger_tests`, `launch_instruction_breakpoints`, `launch_watchpoints`, and `launch_tests`.
- Uses dummy variables/functions as stable watchpoint and instruction-breakpoint targets.

## Control flow
The parent configures breakpoint/watchpoint events and forks a child or coordinates triggering. Trigger helpers read/write dummy data and call dummy functions. Signal or wait handling records traps, and check helpers compare observed trap counts against expectations for local/global and read/write modes.

## Dependencies
The test depends on x86 hardware breakpoint support, perf events, ptrace/signal behavior, and kselftest result helpers from included headers.

## Integration points
It is selected by the breakpoints Makefile on x86 and runs under the kselftest harness. It exercises kernel perf breakpoint plumbing from userspace.

## Risks
- Hardware breakpoint slot counts and permissions can vary under virtualization or constrained perf settings.
- Signals and child coordination are timing-sensitive.
- Address alignment/length behavior is architecture-specific and should not be generalized to arm64.

## Test/build signals
Build signal is successful generation of `breakpoint_test` on x86. Runtime signal is all configured instruction breakpoint and watchpoint scenarios reporting success without missing or extra traps.
