# Research: sources/linux/kernel/events/hw_breakpoint.c

## Purpose
This file implements the architecture-independent hardware breakpoint PMU. It accounts for limited CPU debug-register slots, exposes helpers for user and wide kernel breakpoints, validates breakpoint attributes, and registers the `PERF_TYPE_BREAKPOINT` PMU with perf.

## Important APIs and Data Structures
The central data structures are `struct bp_cpuinfo`, which tracks per-CPU CPU-pinned slots and task-pinned histograms, `struct bp_slots_histogram`, which stores counts of users consuming N slots, and `task_bps_ht`, an `rhltable` keyed by target task. Public APIs include `reserve_bp_slot()`, `release_bp_slot()`, `register_perf_hw_breakpoint()`, `register_user_hw_breakpoint()`, `modify_user_hw_breakpoint()`, `unregister_hw_breakpoint()`, `register_wide_hw_breakpoint()`, `unregister_wide_hw_breakpoint()`, and `hw_breakpoint_is_used()`.

## Control Flow
Initialization builds `task_bps_ht`, initializes fixed or dynamic slot histograms, marks constraints initialized, registers the perf PMU, and installs a die notifier. Event creation flows through `hw_breakpoint_event_init()`, which rejects non-breakpoint events and branch-stack sampling, reserves a slot, parses the architecture breakpoint, and installs a destroy callback. Slot reservation computes the slot type from `bp_type`, checks the worst-case pinned consumption across relevant CPUs and tasks, then records the event in either per-CPU counters or task histograms. Modification temporarily releases the old slot type, attempts the new type, and restores the old reservation on failure.

## Dependencies
The file depends on perf event core types, architecture hooks such as `hw_breakpoint_arch_parse()`, `arch_install_hw_breakpoint()`, `arch_uninstall_hw_breakpoint()`, `hw_breakpoint_exceptions_notify()`, and slot/weight helpers. It also relies on per-CPU rwsems, task `perf_event_mutex`, RCU/rhashtable lookup, CPU masks, notifier registration, capability checks, and perf PMU registration.

## Integration Points
Perf integrates through `struct pmu perf_breakpoint`, whose callbacks reserve, install, uninstall, start, stop, read, and destroy breakpoint events. Kernel users integrate through exported registration helpers, while architecture code supplies breakpoint parsing, installation, exception notification, and optional slot constants/weights. KUnit coverage in `hw_breakpoint_test.c` exercises `hw_breakpoint_is_used()` and capacity accounting.

## Risks
The slot-accounting code has subtle concurrency requirements: task breakpoints can update histograms under read locking, but stable global snapshots require the write side of `bp_cpuinfo_sem`. Any mismatch between per-task `rhltable` membership and histogram updates can produce false `-ENOSPC` or overcommit hardware debug registers. Kernel-space breakpoints are restricted to privileged users to avoid trap recursion attacks. The source snapshot also contains a duplicated `struct mutex *mtx = bp_constraints_lock(bp);` line in `release_bp_slot()`, which is a direct build-risk signal if present in the compiled tree.

## Test and Build Signals
The file builds only when architecture hardware breakpoint hooks and perf event infrastructure are available. Runtime signals include successful `perf_pmu_register()` for `"breakpoint"`, die notifier registration, correct `-EINVAL`, `-EPERM`, and `-ENOSPC` returns, and `hw_breakpoint_is_used()` returning false after all test breakpoints are released.
