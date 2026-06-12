# Research: sources/linux/include/linux/delayacct.h

## Purpose
`delayacct.h` declares per-task delay accounting for block I/O, swap-in, reclaim, thrashing, compaction, write-protect copy, and IRQ/SOFTIRQ delay statistics.

## Important APIs/data structures
When `CONFIG_TASK_DELAY_ACCT` is enabled, `struct task_delay_info` stores a raw spinlock, start timestamps, max/min/total delay counters, counts, and max-delay timestamps for each delay class. The API includes initialization/exit, taskstat export, block I/O ticks, start/end helpers for each accounted wait class, and `delayacct_irq()`. The header exposes `delayacct_key`, `delayacct_on`, and `delayacct_cache`.

Inline wrappers use `static_branch_unlikely(&delayacct_key)` and check `task->delays` before calling the internal `__delayacct_*` functions. Disabled builds provide no-op or zero-return stubs.

## Control flow
Task creation initializes `tsk->delays` if accounting is enabled. Subsystems call start helpers before entering an accounted wait and end helpers afterward. The implementation accumulates duration and count under the task delay lock, then taskstats export reads the aggregate values.

## Dependencies
It depends on UAPI taskstats layout, scheduler task structures, slab caches, raw spinlocks, static keys, and timespec64.

## Integration points
It integrates scheduler-visible task structures with block I/O, memory reclaim, swap, compaction, copy-on-write, IRQ accounting, and taskstats userspace reporting.

## Risks
Missing start/end pairing corrupts accounting. The static key and per-task pointer checks mean code must tolerate accounting being disabled dynamically. Freeing `tsk->delays` is only safe in paths where no concurrent access is possible, as documented by `delayacct_tsk_free()`.

## Test/build signals
Build signals include `CONFIG_TASK_DELAY_ACCT` enabled and disabled. Runtime signals include taskstats reporting nonzero counters for induced waits, static-key disabled paths imposing minimal overhead, and fork/exit paths allocating and freeing delay records correctly.
