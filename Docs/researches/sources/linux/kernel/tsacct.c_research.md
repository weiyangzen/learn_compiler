# Research: sources/linux/kernel/tsacct.c

## Purpose

`tsacct.c` fills taskstats accounting records with basic process accounting and, when extended accounting is enabled, memory and I/O accounting derived from a task.

## Important APIs/Data Structures

- `bacct_add_tsk()` populates elapsed time, birth time, flags, IDs, credentials, CPU times, fault counts, and command name.
- Under `CONFIG_TASK_XACCT`, `xacct_add_tsk()` fills high-water memory and I/O counters.
- `acct_update_integrals()`, `acct_account_cputime()`, and `acct_clear_integrals()` maintain accumulated RSS/VM integral fields in `task_struct`.

## Control Flow

`bacct_add_tsk()` computes elapsed group and task lifetime from `ktime_get_ns()`, converts values to microseconds, derives start time in seconds, copies task exit/fork/superuser/core/signal flags, resolves pid/tgid/ppid in the supplied pid namespace, reads credentials under RCU, and stores CPU/fault/command fields.

For extended accounting, `xacct_add_tsk()` converts accumulated page-time counters into taskstats units, samples high-water RSS/VM from a referenced `mm_struct`, and copies I/O accounting counters. Integral updates compute the delta in CPU time since the previous update and accumulate RSS and VM scaled by elapsed CPU time.

## Dependencies

The file depends on taskstats, scheduler cputime, pid/user namespace ID conversion, accounting flags, jiffies/time conversion, `mm_struct` access, and optional task I/O accounting.

## Integration Points

Taskstats and process accounting callers use these helpers when reporting task exit or queried statistics. User namespace conversion ensures exported uid/gid values match the consumer namespace.

## Risks

Accounting values are sampled and may race with task state changes. `ac_btime` has a 32-bit clamped field alongside `ac_btime64`. Extended memory integrals skip kernel threads and tasks without `mm`. I/O counters are masked to KB granularity.

## Test/Build Signals

Build with and without `CONFIG_TASK_XACCT` and `CONFIG_TASK_IO_ACCOUNTING`. Runtime signals include taskstats output for normal exits, signaled exits, fork-without-exec flags, namespace-specific uid/gid conversion, and monotonic extended accounting after CPU time updates.
