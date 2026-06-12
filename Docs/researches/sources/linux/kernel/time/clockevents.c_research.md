# Research: sources/linux/kernel/time/clockevents.c

## Purpose
`clockevents.c` manages registered clock event devices, which are programmable interrupt sources used by the tick and high-resolution timer code. It handles device registration, state transitions, event programming, frequency changes, CPU hotplug cleanup, device exchange, suspend/resume hooks, and optional sysfs visibility/control.

## Important APIs/Data Structures
Global lists `clockevent_devices` and `clockevents_released` track registered and temporarily released devices. `clockevents_lock` protects device lists and tick selection interactions, while `clockevents_mutex` serializes unbind operations. `struct ce_unbind` passes unbind status through cross-CPU calls. Exported APIs include `clockevent_delta2ns()`, `clockevents_switch_state()`, `clockevents_shutdown()`, `clockevents_tick_resume()`, `clockevents_program_event()`, `clockevents_unbind_device()`, `clockevents_register_device()`, `clockevents_config_and_register()`, `clockevents_update_freq()`, `clockevents_handle_noop()`, and `clockevents_exchange_device()`.

## Control Flow
Device setup typically flows through `clockevents_config_and_register()`: store min/max tick limits, compute mult/shift and nanosecond bounds, then register. Registration initializes state to detached, normalizes the CPU mask, inserts the device under `clockevents_lock`, lets tick code evaluate it through `tick_check_new_device()`, and revisits released devices that may now be useful.

Event programming through `clockevents_program_event()` records the target expiry, validates oneshot state, delegates directly to hrtimer-backed devices when needed, handles coupled clockevent/clocksource devices, computes cycle deltas from `ktime_get()`, and falls back to a forced minimum-delta event when the requested expiry is too close. Optional min-delta auto-adjustment can increase device minimums after reprogramming failures.

Unbind flow is serialized by `clockevents_mutex`. It tries fast removal for detached devices, otherwise asks the target CPU to replace its active tick device. Device exchange detaches old devices into the released list and shuts down newly installed devices before tick code configures them.

## Dependencies
This file depends on `linux/clockchips.h`, hrtimer timekeeping, SMP calls, module ownership, sysfs device model APIs, and `tick-internal.h`. It delegates policy choices to tick code (`tick_check_new_device()`, `tick_install_replacement()`, broadcast helpers, and CPU tick devices).

## Integration Points
Clock event devices are consumed by periodic tick, NOHZ, broadcast tick, and hrtimer high-resolution mode. The sysfs subsystem exposes current devices and unbind controls under a `clockevents` bus when `CONFIG_SYSFS` is enabled. CPU hotplug uses `tick_offline_cpu()` to shut down per-CPU devices and broadcast participation.

## Risks
State transitions must match feature bits; programming a periodic-only device in oneshot mode returns errors and can break tick delivery. Incorrect min/max delta math can cause immediate interrupts, missed interrupts, or overflow. Lock ordering is sensitive: list operations use raw spinlocks, while unbind replacement is mutex-serialized and sometimes cross-CPU. Broadcast devices are intentionally not removable through sysfs.

## Test/Build Signals
Build behavior varies with `CONFIG_GENERIC_CLOCKEVENTS_MIN_ADJUST`, `CONFIG_GENERIC_CLOCKEVENTS_BROADCAST`, `CONFIG_HOTPLUG_CPU`, and `CONFIG_SYSFS`. Runtime signals include warnings from invalid state transitions, deferred messages when min-delta programming repeatedly fails, sysfs current-device output, successful clockevent unbind/replacement, and stable tick behavior across suspend/resume and CPU offline.
