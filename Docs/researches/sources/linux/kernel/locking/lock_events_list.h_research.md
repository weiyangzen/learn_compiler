# Research: sources/linux/kernel/locking/lock_events_list.h

## Purpose
`lock_events_list.h` is the shared event definition list for locking event counters. It is included multiple times with different `LOCK_EVENT()` macro definitions to generate both enum values and debugfs names.

## Important APIs and Data Structures
The file defines symbolic events for paravirtual qspinlocks, qspinlocks, resilient queued spin locks, rwsems, RT locks, rtmutexes, and lockdep. It conditionally includes qspinlock and PV events based on `CONFIG_QUEUED_SPINLOCKS` and `CONFIG_PARAVIRT_SPINLOCKS`.

## Control Flow
There is no executable flow. The preprocessor flow sets a default `LOCK_EVENT(name)` macro if none exists, then expands event declarations in config-gated groups.

## Dependencies
It depends on inclusion context. `lock_events.h` uses it to build `enum lock_events`; `lock_events.c` redefines `LOCK_EVENT(name)` to build a string table. Instrumented locking code must refer to the generated names through `LOCKEVENT_` prefixes or `lockevent_*` macros.

## Integration Points
The list is the single source of truth for counter ids and names. Adding an event here makes it visible to both the enum and debugfs name table when `CONFIG_LOCK_EVENT_COUNTS` is enabled.

## Risks
Ordering is ABI-like for in-kernel counter indexes and debugfs file private ids, so reordering can confuse tooling that assumes stable names. Event names must remain valid C suffixes and meaningful debugfs filenames.

## Test/Build Signals
Build coverage should include queued spinlock, paravirt spinlock, rwsem, RT mutex, and lockdep configurations. Runtime debugfs should expose files for the events compiled into the list, with PV files skipped on native spinlock systems by `lock_events.c`.
