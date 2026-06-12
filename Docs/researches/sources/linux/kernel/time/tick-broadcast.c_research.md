# Research: sources/linux/kernel/time/tick-broadcast.c

## Purpose
This file implements generic tick broadcast support for CPUs whose local clock-event devices are unusable or stop in deep idle. It manages selection of a broadcast device, periodic broadcast delivery, oneshot broadcast delivery for NO_HZ/highres modes, optional per-CPU wakeup devices, suspend/resume, and CPU hotplug cleanup.

## Important APIs/data structures
Core state includes `tick_broadcast_device`, `tick_broadcast_mask`, `tick_broadcast_on`, `tmpmask`, `tick_broadcast_lock`, and in oneshot builds `tick_broadcast_oneshot_mask`, `tick_broadcast_pending_mask`, `tick_broadcast_force_mask`, plus per-CPU `tick_oneshot_wakeup_device`. Important APIs include `tick_install_broadcast_device()`, `tick_is_broadcast_device()`, `tick_broadcast_update_freq()`, `tick_device_uses_broadcast()`, `tick_receive_broadcast()`, `tick_broadcast_control()`, `tick_set_periodic_handler()`, `tick_broadcast_offline()`, `tick_suspend_broadcast()`, `tick_resume_check_broadcast()`, `tick_resume_broadcast()`, `tick_check_oneshot_broadcast_this_cpu()`, `__tick_broadcast_oneshot_control()`, `tick_broadcast_switch_to_oneshot()`, `hotplug_cpu__broadcast_tick_pull()`, and `tick_broadcast_init()`.

## Control flow
Device registration first tries to install a per-CPU oneshot wakeup device; otherwise it evaluates whether the new device is suitable as a broadcast source and replaces the current source if higher rated. Local tick device setup calls `tick_device_uses_broadcast()`, which marks placeholder or C3STOP devices for broadcast and starts periodic or oneshot broadcast as needed. Periodic broadcast intersects online CPUs with `tick_broadcast_mask`, sends remote broadcast IPIs through the affected local device's broadcast method, and optionally runs the local handler after dropping the broadcast lock. Oneshot mode tracks sleeping CPUs in `tick_broadcast_oneshot_mask`, finds expired local deadlines, sends broadcast events, and reprograms the broadcast source to the earliest remaining deadline. Idle enter/exit uses `__tick_broadcast_oneshot_control()` or a wakeup device to stop/restart local devices and manage pending/force masks.

## Dependencies
The file depends on clockevents, cpumask operations, raw spinlocks, SMP broadcast callbacks, hrtimer-backed broadcast devices, hotplug support, suspend/resume hooks, and tick oneshot APIs from `tick-oneshot.c`. It shares `struct tick_device` and internal prototypes through `tick-internal.h` and `tick-sched.h`.

## Integration points
`tick-common.c` calls into this file when selecting local clockevent devices, entering C3STOP broadcast mode, suspending/resuming ticks, and switching periodic handlers. `tick-oneshot.c` calls `tick_broadcast_switch_to_oneshot()` during oneshot transitions. `tick-broadcast-hrtimer.c` registers a pseudo broadcast device whose hrtimer-specific behavior is handled here. `tick-sched.c` invokes broadcast checks from IRQ entry and idle paths.

## Risks
Broadcast masks must remain synchronized with CPU online state, idle state, and local device programming or CPUs may miss timer interrupts. Hrtimer broadcast sources add special constraints because the CPU hosting the hrtimer may not be allowed to enter deep idle. Pending and force masks avoid races around already-expired events, but wrong clearing can cause timer ping-pong or lost wakeups. The global broadcast lock protects state but local handler invocation must happen outside it to avoid deadlocks during mode transitions.

## Test/build signals
Useful configurations include `CONFIG_GENERIC_CLOCKEVENTS_BROADCAST`, `CONFIG_TICK_ONESHOT`, CPU hotplug, suspend/resume, and hrtimer broadcast. Runtime signals are reliable wakeups from C-states, no stuck CPUs during NO_HZ idle, correct `/proc/timer_list` broadcast mask state, successful clockevent replacement, and no warnings about broadcasting to offline CPUs.
