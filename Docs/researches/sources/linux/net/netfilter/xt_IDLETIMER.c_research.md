# Research: sources/linux/net/netfilter/xt_IDLETIMER.c

## Purpose
`xt_IDLETIMER.c` implements the `IDLETIMER` target, resetting a named timer on matching packets and exposing remaining time through sysfs notifications.

## Important APIs/Data Structures
`struct idletimer_tg` tracks list membership, either a `timer_list` or `alarm`, a work item, sysfs attribute, refcount, and timer type. Userspace data is `struct idletimer_tg_info` or revision-1 `struct idletimer_tg_info_v1`.

## Control Flow
Checkentry validates timeout and label, finds or creates a shared timer by label, increments its refcount, and starts or refreshes the timer. Revision 1 can use `ALARM_BOOTTIME` alarms; `send_nl_msg` is rejected. Runtime simply restarts the timer/alarm and continues. Expiry schedules work that calls `sysfs_notify()`. Destroy decrements refcount and, on last user, removes list/sysfs state, cancels timer/alarm and work, and frees memory.

## Dependencies
The file depends on x_tables, timers, alarmtimers, sysfs/kobject, workqueues, mutex/list helpers, and `xt_check_proc_name()`.

## Integration Points
The target is visible to xtables users and to userspace via sysfs attributes under the module-created kobject. Multiple rules can share a label if timer type matches.

## Risks
Shared timer lifetime is protected by a global mutex and refcount; mismatched timer types for the same label are rejected. Sysfs label validation must avoid reserved names. Work and timer cancellation ordering is important during rule deletion.

## Test/Build Signals
Build with alarmtimer and sysfs support. Test valid/invalid labels, zero/huge timeouts, shared-label refcounts, revision-0 timer and revision-1 alarm modes, sysfs remaining-time reads, expiry notifications, and rule deletion while timers are active.
