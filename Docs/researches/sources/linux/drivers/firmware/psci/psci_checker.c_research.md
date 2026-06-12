# Research: sources/linux/drivers/firmware/psci/psci_checker.c

## Purpose
This file implements a late-init PSCI self-test harness. It validates that PSCI-backed CPU hotplug and CPU idle suspend states behave consistently across online CPUs, while accounting for platforms with a uniprocessor Trusted OS resident on one CPU.

## Important APIs/Data Structures
Global state includes `nb_available_cpus`, `tos_resident_cpu`, `nb_active_threads`, and two completions used to coordinate per-CPU suspend test threads. Important routines are `psci_ops_check()`, `hotplug_tests()`, `down_and_up_cpus()`, `suspend_tests()`, `suspend_test_thread()`, and the late init entry `psci_checker()`.

## Control Flow
`psci_checker()` records the online CPU count, verifies required PSCI operations, runs CPU hotplug tests, then runs suspend tests. Hotplug testing first attempts to offline all CPUs, expecting the final CPU to fail with `-EBUSY`, and expects a resident Trusted OS CPU to fail with `-EPERM`. It then repeats the down/up cycle by topology core groups.

Suspend testing pauses normal cpuidle use, creates one high-priority kthread per CPU with usable cpuidle data, releases them together through a completion, and waits until all have completed. Each thread iterates through cpuidle states 1..N for ten cycles, arms a timer for wakeup, disables IRQs, enters the target idle state, then records success, shallower-than-requested entries, or errors.

## Dependencies
The checker depends on PSCI globals from `psci.c`, CPU hotplug APIs, cpuidle driver/device state, topology masks, kernel threads, completions, timers, scheduler priority control, tick broadcast support, and architecture idle entry/exit helpers.

## Integration Points
The file is integrated as a `late_initcall()`, so it runs after PSCI and cpuidle setup but before normal userspace workloads dominate the system. It assumes no concurrent hotplug torture or userspace hotplug activity. It calls `psci_tos_resident_on()` to avoid treating expected Trusted OS denial as a failure.

## Risks
This is intrusive test code: it offlines CPUs and drives deep idle states during boot. Results can be noisy if cpuidle states are unavailable, if timers cannot broadcast, if firmware has platform-specific constraints, or if another subsystem performs CPU hotplug at the same time. The tests assume that PSCI operations are the active CPU enable method when present.

## Test/Build Signals
The primary signal is boot log output from `psci_checker()`, including pass/fail summaries for hotplug and suspend tests. Build requires PSCI, CPU hotplug, cpuidle, kthread, and topology support. Failures are logged as unexpected errno values, missing cpuidle devices, inability to create kthreads, timeout-like suspend errors, or CPUs not returning online.
