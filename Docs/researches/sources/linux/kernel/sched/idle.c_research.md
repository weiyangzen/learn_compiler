# Research: sources/linux/kernel/sched/idle.c

## Purpose

This file implements the generic CPU idle loop and the scheduler class for per-CPU idle tasks. It bridges scheduler state, cpuidle governors, tick/nohz management, CPU hotplug teardown, livepatch state updates, and optional injected idle sleeps.

## Important APIs/Data Structures

- `sched_idle_set_state()` records the current CPU's cpuidle state in the runqueue.
- `cpu_idle_poll_ctrl()` adjusts the global `cpu_idle_force_poll` override used by poll-mode idle.
- `default_idle_call()` is the fallback idle routine when cpuidle is unavailable.
- `cpuidle_idle_call()` chooses and enters cpuidle states, including suspend-to-idle and forced latency limits.
- `do_idle()` is the generic idle loop used by `cpu_startup_entry()` and `play_idle_precise()`.
- `play_idle_precise()` temporarily marks a pinned FIFO kthread as idle and injects idle for a requested duration.
- `DEFINE_SCHED_CLASS(idle)` defines idle class callbacks: `pick_task_idle`, `put_prev_task_idle`, `set_next_task_idle`, `task_tick_idle`, and guards for invalid operations.
- `struct idle_timer` wraps the hrtimer used for precise idle injection.

## Control Flow

Startup enters `cpu_startup_entry()`, marks the task `PF_IDLE`, runs architecture idle preparation, then loops in `do_idle()`. `do_idle()` sets polling, enters tick nohz idle mode, and repeatedly disables interrupts before deciding whether to poll or call cpuidle. If the CPU is offline it reports idle-dead state and calls `arch_cpu_idle_dead()`. Otherwise it runs architecture idle enter/exit hooks, flushes deferred RCU nocb wakeups, and either spins in `cpu_idle_poll()` or enters `cpuidle_idle_call()`.

`cpuidle_idle_call()` first exits quickly if rescheduling is needed. If cpuidle is unavailable, it manages the tick and uses `default_idle_call()`. For suspend-to-idle or forced latency constraints it bypasses or constrains governor selection and enters a deepest acceptable state. For normal multi-state cpuidle it lets `cpuidle_select()` choose a state, stops or retains the tick, calls `cpuidle_enter()`, then reports the result through `cpuidle_reflect()`.

When `need_resched()` ends the idle loop, `do_idle()` folds polling state into preemption state, exits nohz idle, flushes pending SMP callbacks outside RCU read-side sections, calls `schedule_idle()`, and updates livepatch state if needed.

## Dependencies

This file includes `linux/cpuidle.h`, `linux/suspend.h`, `linux/livepatch.h`, `sched.h`, and `smp.h`. It calls cpuidle, tick/nohz, context tracking, tracing, hrtimer, RCU, CPU hotplug, livepatch, and scheduler class helpers. Architecture hooks are weakly defined here and may be overridden by arch code.

## Integration Points

The idle scheduler class is selected when no runnable non-idle task exists. `set_next_task_idle()` updates core scheduling idle state, SCX idle state, idle stats, and PELT idle clock state through `update_idle_rq_clock_pelt()`. `put_prev_task_idle()` updates idle runtime accounting and SCX state. The tick/nohz and cpuidle integration determines whether scheduler ticks stop while idle and how wakeups leave idle. `play_idle_precise()` is exported for kernel clients that need controlled idle injection.

## Risks

Interrupt ordering is critical. The comments around disabling interrupts before the sleep instruction describe missed timer reprogramming hazards. Polling state must be visible before scheduling work is flushed, or wakeups can be lost. `cpu_idle_force_poll` is a simple counter and warns on underflow. `play_idle_precise()` assumes a pinned FIFO kthread without userspace memory and warns if those preconditions are violated. Idle clock and PELT updates must run when transitioning to idle or utilization signals can drift.

## Test/Build Signals

Build coverage depends on cpuidle, nohz, hrtimer, CPU hotplug, livepatch, `CONFIG_GENERIC_CLOCKEVENTS_BROADCAST_IDLE`, and `CONFIG_SCHED_CLASS_EXT` combinations. Runtime signals include successful boot on supported architectures, CPU hotplug offline paths reaching `arch_cpu_idle_dead()`, suspend-to-idle behavior, nohz idle tick stop/restart behavior, scheduler stats such as `sched_goidle`, and absence of warnings from idle-task dequeue/switching guards.
