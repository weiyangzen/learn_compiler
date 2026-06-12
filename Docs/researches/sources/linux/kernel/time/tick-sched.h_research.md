# Research: sources/linux/kernel/time/tick-sched.h

## Purpose
This header defines the core per-CPU tick data structures used by the generic tick subsystem. It describes local tick device mode, scheduler tick/nohz state flags, the `tick_sched` state block, and prototypes needed by tick common, oneshot, broadcast, and scheduler tick code.

## Important APIs/data structures
`enum tick_device_mode` distinguishes periodic and oneshot tick devices. `struct tick_device` binds a `clock_event_device` to its current mode. `TS_FLAG_*` bits record idle, stopped, idle-active, last timekeeper, NO_HZ, and high-resolution states. `struct tick_sched` contains flags, hrtimer state, last/next tick times, jiffies/timer expiry snapshots, idle/iowait accounting fields protected by a seqcount, full-dynticks dependency mask, and clock-change notification bits. Prototypes include `tick_get_tick_sched()`, `tick_setup_sched_timer()`, `tick_sched_timer_dying()`, and `__tick_broadcast_oneshot_control()`.

## Control flow
The header has no direct runtime flow, but its fields drive `tick-sched.c` state transitions. `TS_FLAG_INIDLE`, `TS_FLAG_IDLE_ACTIVE`, and `TS_FLAG_STOPPED` determine IRQ-entry, idle-stop, and idle-exit behavior. `sched_timer` is the per-CPU hrtimer used to emulate periodic ticks. Timer expiry snapshots are filled before stopping the tick and consumed when programming the clockevent. Conditional stubs provide safe behavior when oneshot or broadcast support is not configured.

## Dependencies
It depends on hrtimer definitions and clockevent types. It is included by `tick-internal.h` and tick implementation files, so the structure layout is shared across the subsystem.

## Integration points
`tick-common.c` stores one `struct tick_device` per CPU. `tick-oneshot.c` changes `tick_device.mode`. `tick-sched.c` owns per-CPU `struct tick_sched` instances and updates all flag/accounting fields. `tick-broadcast.c` calls `__tick_broadcast_oneshot_control()` through this header when local devices enter or exit broadcast oneshot mode.

## Risks
Fields in `struct tick_sched` are read and written from IRQ, idle, hotplug, and scheduler contexts, so assumptions about interrupt state and seqcount protection matter. Misinterpreting flag combinations can lead to double-stopping or failing to restart the tick. Preserving selected accounting fields during CPU teardown is important because users may query cumulative idle/iowait data after tick state reset.

## Test/build signals
Build signals come from configurations with and without `CONFIG_TICK_ONESHOT` and `CONFIG_GENERIC_CLOCKEVENTS_BROADCAST`. Runtime behavior is validated through NO_HZ idle accounting, tick stop/restart transitions, broadcast oneshot control, and CPU hotplug teardown.
