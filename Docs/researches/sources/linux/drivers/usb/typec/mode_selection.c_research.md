# Research: sources/linux/drivers/usb/typec/mode_selection.c

## Purpose
`mode_selection.c` implements automatic prioritized Type-C alternate-mode activation for a partner. It gathers activatable partner altmodes, orders them by priority, tries them in sequence, and reacts to asynchronous success/failure updates from altmode drivers.

## Important APIs/Data Structures
- `struct mode_state` tracks SVID, priority, last error, and list linkage.
- `struct mode_selection` owns the prioritized mode list, lock, delayed work, partner pointer, active SVID, retry delay, and entry timeout.
- `struct mode_order` is used while walking partner altmode child devices and invoking `alt->ops->activate()`.
- Exported APIs are `typec_mode_selection_start()`, `typec_mode_selection_delete()`, and `typec_altmode_state_update()`.

## Control Flow
- Start rejects USB4 partners and already-running selections, allocates state, walks partner child devices to collect altmodes that have an `activate` op and a port-side partner, sorts by priority, then schedules delayed work.
- The worker checks the first mode in the list. If already active, it cleans the list. If a different mode is active, it exits that mode first. If the current mode has an error, it deactivates and drops it. Otherwise, it calls activation and arms a timeout.
- `typec_altmode_state_update()` updates the current mode's error, records active SVID on success, and immediately reschedules work when a pending timeout is canceled.
- Delete cancels work synchronously, frees all mode states, destroys the mutex, and clears `partner->sel`.

## Dependencies
- Depends on Type-C partner and altmode internals from `class.h`, list sorting, mutexes, delayed work, and `typec_altmode_get_partner()`.
- Altmode drivers must implement `ops->activate()` and report completion with `typec_altmode_state_update()`.

## Integration Points
- Called by Type-C class/partner users that want policy-driven altmode entry.
- Uses altmode priority values maintained by `class.c` sysfs logic.
- Coordinates with port drivers through altmode activate callbacks; lock is deliberately dropped during callback invocation to avoid deadlocks.

## Risks
- `mode_selection_activate()` depends on `mode_list` remaining invariant while the mutex is dropped.
- Missing completion callbacks cause timeout-driven failure and fallback to lower-priority modes.
- The comparator returns only `-1` or `1`, so equal priorities are not considered equal; priority assignment code should avoid duplicates.
- USB4 partners are rejected because USB4 mode management is separate.

## Test/Build Signals
- Build validates exported symbol dependencies against Type-C altmode APIs.
- Runtime signals include ordered activation attempts, timeout handling, fallback after failure, cleanup on success, and safe deletion while delayed work may be pending.
