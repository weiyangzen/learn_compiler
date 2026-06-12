# Research: sources/linux/kernel/watchdog_perf.c

## Purpose

`watchdog_perf.c` implements the perf/NMI hardlockup detector backend. It creates one pinned hardware perf event per CPU, uses event overflows as NMI watchdog samples, and forwards suspected stalls to the common hardlockup reporting code.

## Important APIs and Data Structures

- Per-CPU `watchdog_ev` stores the active `struct perf_event *` for the local CPU.
- `watchdog_cpus` counts CPUs with active perf watchdog events and gates the one-time "Enabled" log message.
- `wd_hw_attr` is the primary perf event attribute, defaulting to hardware CPU cycles; `fallback_wd_hw_attr` retries with the same default shape if primary creation fails.
- Optional timestamp filtering uses per-CPU `last_timestamp`, `nmi_rearmed`, and global `watchdog_hrtimer_sample_threshold` when `CONFIG_HARDLOCKUP_CHECK_TIMESTAMP` is enabled.
- Main entry points include `watchdog_update_hrtimer_threshold()`, `watchdog_hardlockup_enable()`, `watchdog_hardlockup_disable()`, `hardlockup_detector_perf_adjust_period()`, `hardlockup_detector_perf_stop()`, `hardlockup_detector_perf_restart()`, `arch_perf_nmi_is_available()`, `watchdog_hardlockup_probe()`, and `hardlockup_config_perf_event()`.

## Control Flow

`watchdog_hardlockup_probe()` first asks the weak architecture hook `arch_perf_nmi_is_available()`, validates that `hw_nmi_get_sample_period(watchdog_thresh)` returns a usable period, then creates and immediately releases a temporary perf event on the current CPU. Failure permanently disables the perf NMI watchdog for this boot path.

When a CPU is enabled, `watchdog_hardlockup_enable()` creates a perf event with `hardlockup_detector_event_create()`. That helper fills the sample period from `watchdog_thresh`, tries `wd_hw_attr`, and falls back to `fallback_wd_hw_attr` if creation fails. On success, enable stores the event in the per-CPU slot, initializes timestamp filtering state, and calls `perf_event_enable()`.

On overflow, `watchdog_overflow_callback()` resets `event->hw.interrupts` so perf throttling does not disable the watchdog, exits during panic, optionally rejects samples that arrived too soon relative to the hrtimer threshold, and calls `watchdog_hardlockup_check(smp_processor_id(), regs)`. Disable reverses enable by disabling and releasing the local perf event and clearing `watchdog_ev`.

Period adjustment and global stop/restart are auxiliary interfaces: frequency changes can call `hardlockup_detector_perf_adjust_period()` to update the active event period, while architecture-specific perf errata handling can stop and restart all online CPU events while CPUs are held. The boot parameter path can call `hardlockup_config_perf_event()` to switch the primary event from hardware cycles to a raw perf event config.

## Dependencies

This file depends on perf event kernel counters, hardware NMI sample-period helpers, per-CPU storage, panic state, IRQ register capture, watchdog globals and hardlockup reporting from `watchdog.c`, optional timestamp filtering with monotonic fast time, and architecture hooks for NMI availability and perf errata handling.

## Integration Points

The file supplies the hardlockup backend hooks consumed by the central watchdog coordinator. `watchdog.c` calls `watchdog_hardlockup_probe()` during init/retry, `watchdog_hardlockup_enable()` and `watchdog_hardlockup_disable()` during per-CPU watchdog start/stop, and `watchdog_update_hrtimer_threshold()` when the softlockup sample period changes. Boot parsing in `watchdog.c` delegates raw event configuration through `hardlockup_config_perf_event()`.

## Risks

Perf event creation can fail because the PMU or NMI delivery is unavailable, because no valid sample period exists, or because pinned hardware counters are exhausted. The detector permanently consumes one hardware PMU counter per active CPU. Timestamp filtering mitigates false positives when CPU-cycle NMIs arrive faster than hrtimer samples, but stale clock behavior is handled by rearming only a limited number of times. Event lifetime is per-CPU; enabling or disabling on the wrong CPU triggers warnings and risks releasing the wrong perf event.

## Test and Build Signals

Build signal is perf-based hardlockup detector support with `linux/perf_event.h` and architecture NMI sample-period helpers. Runtime signals include successful probe without "Perf NMI watchdog permanently disabled", one active per-CPU `watchdog_ev` after enable, the "Permanently consumes one hw-PMU counter" message on first activation, overflow callbacks invoking common hardlockup reporting under injected stalls, period adjustment after threshold or frequency changes, clean stop/restart across all online CPUs, and no perf event leaks after CPU hotplug or watchdog reconfiguration.
