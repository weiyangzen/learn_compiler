# Research: sources/linux/tools/testing/selftests/breakpoints/step_after_suspend_test.c

## Purpose
This selftest checks that single-step/debug state behaves correctly across a system suspend/resume cycle. It coordinates a traced child, triggers suspend, and verifies the kernel can still single-step after resume.

## Important APIs/data structures
- Functions include `child`, `run_test`, `get_suspend_success_count_or_fail`, `suspend`, and `main`.
- Uses ptrace-style child control, CPU affinity, wait status checks, `/sys/power` suspend controls, and suspend statistics.
- Reads suspend success counters to confirm that a real suspend occurred.

## Control flow
`main` selects CPUs or test scope and invokes `run_test`. The test starts a child pinned to a CPU, sets up tracing/single-step state, requests system suspend through `suspend`, resumes, and validates child stop/single-step behavior. Suspend success counters are checked to distinguish unsupported suspend from debug failures.

## Dependencies
The test depends on a system that supports suspend/resume from userspace, writable power-management sysfs controls, ptrace, CPU affinity APIs, and appropriate privileges.

## Integration points
It is always built by the breakpoints Makefile and runs as a kselftest for debug-register preservation across power management.

## Risks
- It is disruptive: triggering suspend may not be acceptable in all CI environments.
- Hardware, firmware, and virtualization strongly affect whether suspend succeeds.
- Failures can come from power-management setup rather than breakpoint/single-step logic.

## Test/build signals
Build signal is successful generation of `step_after_suspend_test`. Runtime signal is a successful suspend counter increment and successful post-resume single-step validation; unsupported suspend should be reported distinctly from test failure.
