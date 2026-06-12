# Research: sources/linux/kernel/locking/lock_events.c

## Purpose
`lock_events.c` implements debugfs reporting for optional locking event counters. It exposes per-event aggregate counts under `/sys/kernel/debug/lock_event_counts`.

## Important APIs and Data Structures
`lockevent_names[]` is generated from `lock_events_list.h` plus a special `.reset_counts` entry. `DEFINE_PER_CPU(unsigned long, lockevents[lockevent_num])` stores low-overhead counters. The weak `lockevent_read()` can be overridden by another implementation. `fops_lockevent` wires read, write, and seek operations.

## Control Flow
Reads identify the event id from `inode->i_private`, sum that counter across possible CPUs, and return the value. Writes only act on `.reset_counts`; they iterate CPUs and zero all event counters. `fs_initcall(init_lockevent_counts)` creates the debugfs directory and one root-readable file per non-skipped event.

## Dependencies
The file depends on debugfs, scheduler CPU iteration, simple file helpers, and `lock_events.h`. With paravirt spinlocks, it checks `pv_is_native_spin_unlock()` to hide PV-only events on bare metal.

## Integration Points
Locking primitives include `lock_events.h` and increment counters at interesting slow paths. Debugfs provides the user-visible aggregation and reset control.

## Risks
Reading and resetting are intentionally slow and root-limited. Counts are per-CPU and use relaxed updates, so occasional lost updates are accepted. Debugfs creation failure only logs a warning and disables observability.

## Test/Build Signals
Build requires `CONFIG_LOCK_EVENT_COUNTS`. Runtime checks include directory creation, event files matching enabled config combinations, PV event skipping on native spinlocks, count increments under lock stress, and reset behavior through `.reset_counts`.
