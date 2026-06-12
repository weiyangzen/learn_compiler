# Research: sources/linux/kernel/events/hw_breakpoint_test.c

## Purpose
This file is a KUnit suite for hardware breakpoint constraint accounting. It fills simulated real breakpoint slots with kernel perf breakpoint events and verifies that CPU-targeted, task-targeted, all-CPU, and mixed registrations fail or succeed according to slot limits.

## Important APIs and Data Structures
The suite uses `struct perf_event`, `struct perf_event_attr`, `hw_breakpoint_init()`, `perf_event_create_kernel_counter()`, `unregister_hw_breakpoint()`, `hw_breakpoint_slots()`, and `hw_breakpoint_is_used()`. Local state consists of `break_vars[]` as target addresses, `test_bps[]` as registered event handles, and `__other_task` as a lazily created kthread target.

## Control Flow
Each test starts with an index into `test_bps[]`, uses `fill_one_bp_slot()` or `fill_bp_slots()` to consume available slots, and then asserts that additional conflicting registrations return `-ENOSPC`. Tests cover one CPU, many CPUs, one task on all CPUs, two tasks on all CPUs, one task pinned to one CPU, mixed task breakpoints, and transitions between all-CPU and CPU-specific task accounting. Suite init skips if fewer than two CPUs are online or if breakpoints are already in use; suite exit unregisters all retained events, stops the dummy task, and verifies no hardware breakpoints remain in use.

## Dependencies
The test depends on KUnit, online CPU iteration, kernel threads, perf kernel counters, hardware breakpoint slot availability, and the production accounting logic in `hw_breakpoint.c`. It also depends on architecture support for `TYPE_DATA` slots and one-byte read/write hardware breakpoints.

## Integration Points
The suite is registered with `kunit_test_suites()` under the name `hw_breakpoint`. It exercises the public registration path rather than internal-only helpers, so failures reflect interactions between perf event creation, hardware breakpoint initialization, slot reservation, and cleanup.

## Risks
The suite is environment-sensitive: it skips on single-CPU systems, on systems already using hardware breakpoints, and when a test needs more slots than the architecture provides. `MAX_TEST_BREAKPOINTS` bounds large CPU-count runs, so `fill_bp_slots()` may stop early to avoid overrunning storage. Dummy kthread creation is used only as a target task, so failures there invalidate multi-task cases.

## Test and Build Signals
Successful build requires `CONFIG_KUNIT`-compatible test infrastructure and hardware breakpoint headers. Passing tests signal that capacity accounting rejects overcommit, preserves CPU independence where expected, blocks global CPU breakpoints when task usage saturates every CPU, and fully cleans state after unregistering events.
