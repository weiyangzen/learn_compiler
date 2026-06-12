# Research: sources/linux/kernel/watchdog.c

## Purpose

`watchdog.c` is the central lockup detector coordinator. It manages global watchdog enable state, boot parameters, sysctl/sysfs controls, softlockup detection through per-CPU hrtimers and stop-work callbacks, optional hardlockup counter checks, CPU hotplug reconfiguration, and initialization/retry of hardlockup backends.

## Important APIs and Data Structures

- Global configuration includes `watchdog_enabled`, `watchdog_user_enabled`, hard/soft user-enable flags, `watchdog_thresh`, `watchdog_thresh_next`, `watchdog_hardlockup_available`, `watchdog_cpumask`, and `watchdog_mutex`.
- Hardlockup counter mode uses per-CPU `hrtimer_interrupts`, saved/missed counters, `watchdog_hardlockup_warned`, `watchdog_hardlockup_touched`, and `watchdog_hardlockup_miss_thresh`.
- Softlockup state uses per-CPU `watchdog_touch_ts`, `watchdog_report_ts`, `watchdog_hrtimer`, `softlockup_completion`, `softlockup_stop_work`, plus global `sample_period` and `watchdog_allowed_mask`.
- Optional interrupt-storm diagnostics keep sampled CPU utilization in `cpustat_old`, `cpustat_util`, `cpustat_tail`, and IRQ snapshots.
- Public or externally used entry points include `hardlockup_detector_disable()`, `arch_touch_nmi_watchdog()`, `watchdog_hardlockup_touch_cpu()`, `watchdog_hardlockup_check()`, weak hardlockup backend hooks, `touch_softlockup_watchdog*()`, `lockup_detector_online_cpu()`, `lockup_detector_offline_cpu()`, `lockup_detector_reconfigure()`, `lockup_detector_soft_poweroff()`, `lockup_detector_retry_init()`, and `lockup_detector_init()`.

## Control Flow

Boot parameters first adjust defaults through `nmi_watchdog=`, `softlockup_panic=`, `nowatchdog`, `nosoftlockup`, and `watchdog_thresh=` handlers. `lockup_detector_init()` initializes `watchdog_cpumask` from housekeeping timer CPUs, probes the hardlockup backend, records whether retry is allowed, and calls `lockup_detector_setup()`. Setup computes `watchdog_enabled`, runs `__lockup_detector_reconfigure()`, and marks softlockup infrastructure initialized when built.

Reconfiguration is serialized by `watchdog_mutex` for sysctl paths and by `cpus_read_lock()` inside `__lockup_detector_reconfigure()`. The sequence stops hardlockup backends, stops all softlockup hrtimers, updates `watchdog_thresh` after timers are stopped if the threshold changed, recomputes `sample_period`, recomputes enable bits, starts softlockup timers on the allowed mask when enabled, then restarts hardlockup backends.

Softlockup detection starts per CPU in `watchdog_enable()`: initialize a completion, start a pinned hard hrtimer with `watchdog_timer_fn()`, initialize timestamps, and enable the hardlockup backend if configured. Each hrtimer tick kicks hardlockup counting, schedules `softlockup_fn()` through `stop_one_cpu_nowait()` once the prior completion is done, forwards the hrtimer, handles virtual machine pause compensation, samples CPU/IRQ stats, honors delayed touch markers, and checks `is_softlockup()`. A detected softlockup emits diagnostics, optional all-CPU backtraces, taints the kernel, calls `sys_info()`, and may panic after the configured threshold count.

Hardlockup counter mode increments per-CPU hrtimer interrupt counts in `watchdog_hardlockup_kick()` and delegates buddy checking to `watchdog_buddy_check_hardlockup()`. `watchdog_hardlockup_check()` honors explicit touches, compares saved versus current hrtimer counts, suppresses repeat reports, prints stack/register state and optional all-CPU backtraces, calls `sys_info()`, and invokes `nmi_panic()` if configured.

## Dependencies

This file depends on CPU hotplug and cpumasks, hrtimers, stop-machine/cpu-stop work, completions, per-CPU variables, scheduler clocks and isolation housekeeping masks, KVM pause detection, printk/backtrace/register dumping, panic and taint infrastructure, sysctl and sysfs when configured, IRQ statistics for interrupt-storm diagnostics, and hardlockup backend hooks supplied by files such as the perf or buddy detector implementations.

## Integration Points

Hardlockup backends override the weak `watchdog_hardlockup_*` hooks and use shared variables such as `watchdog_enabled`, `watchdog_thresh`, and `watchdog_hardlockup_miss_thresh`. CPU hotplug callbacks call `lockup_detector_online_cpu()` and `lockup_detector_offline_cpu()` to enable or disable per-CPU watchdogs based on `watchdog_allowed_mask`. Sysctl entries under `kernel` expose watchdog, threshold, cpumask, hardlockup, and softlockup controls. Sysfs exposes optional hardlockup and softlockup counters. Scheduler and other code paths can call touch APIs to defer false reports during known long sections.

## Risks

False positives are the main risk: reconfiguration must stop timers before changing thresholds, virtual machine pauses must refresh timestamps, CPU hotplug must coordinate with backend state, and hardlockup counter mode must honor explicit touches. The softlockup hrtimer runs in hard timer context and offloads timestamp refresh to `stop_one_cpu_nowait()`, so completion handling must remain balanced during disable. Backtrace serialization uses global bit locks to prevent multiple CPUs dumping at once; missing unlocks on non-panic paths would suppress later reports. Sysctl writes race with runtime state unless they hold `watchdog_mutex` and run the reconfiguration sequence.

## Test and Build Signals

Build signals vary by `CONFIG_SOFTLOCKUP_DETECTOR`, `CONFIG_HARDLOCKUP_DETECTOR`, `CONFIG_HARDLOCKUP_DETECTOR_COUNTS_HRTIMER`, `CONFIG_SOFTLOCKUP_DETECTOR_INTR_STORM`, `CONFIG_SYSCTL`, `CONFIG_SYSFS`, and `CONFIG_SMP`. Runtime signals include boot log messages for nohz_full and NMI support, working `/proc/sys/kernel/watchdog*` controls, correct CPU mask reconfiguration, hotplug enable/disable without warnings, softlockup and hardlockup counters increasing after injected stalls, expected panic behavior when configured, and no hrtimer/completion leaks after repeated reconfiguration.
