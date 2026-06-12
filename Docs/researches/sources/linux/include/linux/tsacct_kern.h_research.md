# Research: sources/linux/include/linux/tsacct_kern.h

## Purpose
This header declares taskstats accounting hooks for basic accounting and extended per-task accounting.

## Important APIs/data structures
- `bacct_add_tsk()` fills basic accounting data for a task when `CONFIG_TASKSTATS` is enabled.
- `xacct_add_tsk()`, `acct_update_integrals()`, `acct_account_cputime()`, and `acct_clear_integrals()` support extended accounting under `CONFIG_TASK_XACCT`.
- The functions operate on `struct taskstats`, `struct task_struct`, and namespace arguments.

## Control flow
Taskstats collection calls the accounting helpers to snapshot task state and update integral counters. When the relevant Kconfig options are disabled, inline stubs make the calls no-ops.

## Dependencies
The header includes `linux/taskstats.h` and depends on task, user namespace, and pid namespace declarations from surrounding kernel code.

## Integration points
It integrates task exit/accounting paths, taskstats netlink reporting, namespace-aware accounting, and CPU-time/resource accounting.

## Risks
Disabled configs silently skip accounting, so users must not assume data is populated. Accounting updates need to be called at the correct task lifecycle points to avoid stale or double-counted values.

## Test/build signals
Signals include builds with taskstats and extended accounting enabled/disabled, taskstats reports containing expected fields, and no-op behavior in stub configurations.
