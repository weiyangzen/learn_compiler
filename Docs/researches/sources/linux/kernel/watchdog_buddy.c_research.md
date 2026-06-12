# Research: sources/linux/kernel/watchdog_buddy.c

## Purpose

`watchdog_buddy.c` provides a hardlockup detector backend that uses neighboring CPUs as buddies. Instead of relying on perf NMIs, each CPU's watchdog hrtimer checks whether the next enabled CPU's hrtimer interrupt counter is advancing.

## Important APIs and Data Structures

- `watchdog_cpus` is a static cpumask of CPUs currently participating in buddy hardlockup checking.
- `watchdog_next_cpu()` wraps through `watchdog_cpus` and returns `nr_cpu_ids` when no other CPU should be checked.
- `watchdog_hardlockup_probe()` selects buddy-mode behavior by setting `watchdog_hardlockup_miss_thresh` to `3` and reporting success.
- `watchdog_hardlockup_enable()` touches the joining CPU and its next buddy before publishing the CPU in `watchdog_cpus`.
- `watchdog_hardlockup_disable()` touches the next buddy before removing a CPU from `watchdog_cpus`.
- `watchdog_buddy_check_hardlockup()` is called from the central hrtimer kick path and asks the shared hardlockup checker to validate the next CPU.

## Control Flow

During probe, the backend raises the tolerated missed-count threshold to three samples, reflecting that buddy checks can see transient CPU hotplug and scheduling timing windows. Enabling a CPU first calls `watchdog_hardlockup_touch_cpu(cpu)` so other CPUs do not immediately report it before its local hrtimer has fired. It also touches the CPU that this new CPU will check next, then uses `smp_wmb()` before adding the new CPU to `watchdog_cpus`.

Disabling a CPU computes the next CPU before clearing the mask. If a previous CPU will inherit responsibility for that next CPU, the code touches that next CPU to prevent a false positive caused by recently saved hrtimer state. A write barrier ensures the touch is visible before the mask change.

On each watchdog hrtimer kick, `watchdog_buddy_check_hardlockup()` finds the next CPU after the current one. If there is no peer CPU it returns. Otherwise it executes `smp_rmb()` paired with the enable/disable write barriers, then calls `watchdog_hardlockup_check(next_cpu, NULL)` to reuse the central missed-hrtimer hardlockup logic.

## Dependencies

This file depends on cpumask operations, per-CPU identity through `smp_processor_id()`, memory barriers, and hardlockup helper APIs defined by the central watchdog implementation: `watchdog_hardlockup_miss_thresh`, `watchdog_hardlockup_touch_cpu()`, and `watchdog_hardlockup_check()`.

## Integration Points

The file implements the weak hardlockup backend hooks declared in `watchdog.c`: `watchdog_hardlockup_probe()`, `watchdog_hardlockup_enable()`, and `watchdog_hardlockup_disable()`. The central watchdog hrtimer path calls `watchdog_buddy_check_hardlockup()` after incrementing the local hrtimer interrupt counter, allowing a CPU to monitor its next buddy's progress.

## Risks

The correctness of this backend depends on CPU hotplug ordering and barriers. If a CPU is visible in `watchdog_cpus` before its watchdog timestamp is touched, another CPU can falsely report a hardlockup. If disable does not touch the inherited next CPU, the previous CPU can check stale saved state too quickly. Single-CPU or one-enabled-CPU configurations must return without checking, which is why `watchdog_next_cpu()` maps self-wrap to `nr_cpu_ids`.

## Test and Build Signals

Build signal is selection of the buddy hardlockup backend together with the central hrtimer-counting hardlockup support. Runtime signals include successful hardlockup probe, `watchdog_hardlockup_miss_thresh` becoming `3`, CPU online/offline transitions without false positives, no reports when only one CPU is enabled in `watchdog_cpus`, and expected hardlockup reports when a monitored CPU stops advancing its hrtimer interrupt counter.
