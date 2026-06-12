# Research: sources/linux/include/linux/hrtimer.h

## Purpose
This is the main high-resolution timer API header, combining hrtimer modes, sleeper support, expiry helpers, timer setup/start/cancel/query APIs, sleep helpers, queue processing, CPU hotplug hooks, and high-resolution feature gates.

## Important APIs/Data Structures
It defines `enum hrtimer_mode`, `struct hrtimer_sleeper`, expiry setters/getters, high-res status helpers, timerfd hooks, setup functions, `hrtimer_start_range_ns`, `hrtimer_start`, cancel APIs, remaining-time APIs, active/queued checks, callback update, forward helpers, nanosleep/schedule timeout APIs, and init/hotplug functions.

## Control Flow
Callers initialize a timer with a callback and clock, set expiry or start directly, callback returns restart/no-restart, and callers cancel or forward as needed. Sleep helpers wrap hrtimers around task wakeups.

## Dependencies
It includes hrtimer defs/types/rearm plus ktime, timerqueue/rbtree through included headers, list, init, percpu, and timer infrastructure.

## Integration Points
Kernel subsystems use hrtimers for precise timeouts, scheduling, networking, drivers, timerfd, nanosleep, and CPU hotplug timer migration.

## Risks
Mode flags affect absolute/relative time, pinning, soft/hard interrupt context, and lazy rearm behavior. Callback update is only safe while not queued. Low-resolution adjustments can affect timeout calculations.

## Test/Build Signals
Build with high-res timers, low-res time, PREEMPT_RT, TIMERFD, and CPU hotplug variants. Runtime tests should cover start/cancel races, periodic forwarding, nanosleep, pinned timers, and soft/hard callback contexts.
