# Research: sources/linux/kernel/delayacct.c

## Purpose
`delayacct.c` implements per-task delay accounting for CPU wait, block I/O, memory reclaim/freepage waits, thrashing, swap-in, compaction, write-protect copy, and IRQ delay. It stores per-task delay counters and exports aggregated values through taskstats while allowing runtime enable/disable via boot parameter and sysctl.

## Important APIs and Data Structures
- `DEFINE_STATIC_KEY_FALSE(delayacct_key)` gates hot-path accounting.
- `delayacct_on` is the global runtime state; `delayacct_cache` allocates `struct task_delay_info`.
- `delayacct_init()` creates the slab cache, initializes the init task, and applies the boot-time state.
- `__delayacct_tsk_init()` allocates and initializes a task's delay info.
- Start/end APIs such as `__delayacct_blkio_start/end()`, `__delayacct_freepages_start/end()`, `__delayacct_swapin_start/end()`, and similar functions measure delays.
- `delayacct_add_tsk()` copies CPU and delay accounting into `struct taskstats`.

## Control Flow
Boot parameter `delayacct` sets `delayacct_on` before initialization. `delayacct_init()` creates the task delay slab and toggles the static key. When an instrumented wait starts, the corresponding start helper stores `local_clock()` in `current->delays`. The end helper calls `delayacct_end()`, which computes elapsed nanoseconds, locks the task delay struct, updates total/count/min/max fields, and records real time for new maxima.

`delayacct_add_tsk()` snapshots CPU runtime, scheduler wait data, and all protected delay fields into a taskstats record, using overflow-to-zero behavior for totals. Sysctl `kernel/task_delayacct` toggles accounting through `set_delayacct()` and requires `CAP_SYS_ADMIN` for writes.

## Dependencies
The file depends on scheduler cputime and sched_info fields, taskstats structures, raw spinlocks, slab allocation, static branches, proc sysctl, capabilities, and clock/timekeeping helpers.

## Integration Points
Task creation calls task delay initialization through delayacct wrappers. Scheduler, block I/O, memory management, compaction, swap, and IRQ accounting sites call the start/end helpers when the static key is active. Taskstats collection calls `delayacct_add_tsk()` and `__delayacct_blkio_ticks()`.

## Risks
Accounting assumes `tsk->delays` exists at instrumented sites; missing allocation would cause callers to fail unless wrappers guard access. Some scheduler fields are intentionally read without locking, so CPU delay snapshots are approximate. Total fields use overflow detection that resets to zero, meaning nonzero counts with zero totals signal overflow. Runtime toggling changes future accounting but does not clear historical per-task counters.

## Test/Build Signals
Build coverage depends on delay accounting and optional `CONFIG_PROC_SYSCTL`. Runtime signals include booting with `delayacct`, toggling `/proc/sys/kernel/task_delayacct`, observing taskstats delay fields under I/O and memory pressure, and verifying static-key disabled paths avoid hot-path accounting overhead.
