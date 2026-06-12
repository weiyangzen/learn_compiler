# Research: sources/linux/include/linux/hrtimer_defs.h

## Purpose
This header defines internal hrtimer base structures used to organize active timers per CPU and per clock base.

## Important APIs/Data Structures
`struct hrtimer_clock_base` stores the owning CPU base, clock index/id, sequence counter, next expiry, currently running timer, timerqueue head, and clock offset. `enum hrtimer_base_type` lists hard and soft bases for monotonic, realtime, boottime, and TAI clocks. `struct hrtimer_cpu_base` stores the per-CPU lock, active base bitmap, high-res state, deferred rearm state, stats, RT locks/waiters, next timers, deferred expiry, clock bases, and call-single data.

## Control Flow
Hrtimer core enqueues timers into a clock base's timerqueue, tracks per-CPU next expiry, runs callbacks under base locks, and uses soft/hard base separation plus deferred rearm flags to manage interrupt programming.

## Dependencies
It includes ktime, timerqueue, and seqlock headers, and relies on raw spinlocks, call-single data, and configuration flags.

## Integration Points
`hrtimer.h` includes this file; hrtimer core, tick, scheduler hrtick, and CPU hotplug code use these base layouts.

## Risks
These structures are concurrency-critical and cacheline-sensitive. Field layout and locking semantics affect cross-CPU enqueue/removal, PREEMPT_RT behavior, high-res hang detection, and softirq expiry.

## Test/Build Signals
Build with 32/64-bit, high-res timers, PREEMPT_RT, and CPU hotplug. Runtime stress should cover cross-CPU timer migration, soft timers, clock changes, deferred rearm, and timer interrupt hang detection.
