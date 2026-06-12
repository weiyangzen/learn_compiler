# Research: sources/linux/net/netfilter/ipvs/ip_vs_rr.c

## Purpose

`ip_vs_rr.c` implements the basic IPVS round-robin scheduler named `rr`. It rotates through the destination list and returns the next non-overloaded destination with positive weight.

## Important APIs/Data Structures

- `ip_vs_rr_init_svc()` initializes `svc->sched_data` to the service destination list head.
- `ip_vs_rr_del_dest()` repairs the current cursor when the destination being deleted is the cursor.
- `ip_vs_rr_schedule()` advances the cursor and selects a destination.
- `ip_vs_rr_scheduler` registers the scheduler and its service/destination callbacks.

## Control Flow

When a service binds to `rr`, `sched_data` starts at `&svc->destinations`. Scheduling takes `svc->sched_lock`, resumes from the saved cursor, and scans forward under RCU list traversal. It can make a second pass if the cursor was not the list head, which avoids missing destinations after cursor movement or deletion. On hit, it stores the selected destination's list node back in `sched_data` and returns the destination.

When a destination is removed, `ip_vs_rr_del_dest()` adjusts `sched_data` if it still points at the deleted node.

## Dependencies

- Depends on IPVS scheduler registration and service locking from `<net/ip_vs.h>`.
- Uses list and RCU traversal helpers for destination iteration.
- Uses `ip_vs_scheduler_err()` from scheduler core for no-destination diagnostics.

## Integration Points

- The service lifecycle calls `init_service` and `del_dest` hooks through the scheduler core.
- Runtime scheduling is invoked by `ip_vs_schedule()` for services using `rr`.
- Destination weights are treated as enable/disable values rather than proportional weights.

## Risks

- Correct cursor maintenance depends on holding `svc->sched_lock`.
- The scheduler ignores relative weights except for zero-weight quiescing.
- List mutation during scheduling is safe only under the expected IPVS RCU and lock discipline.

## Test/Build Signals

- Builds as the `rr` scheduler module.
- Runtime debug logs show the selected destination and counters.
- Tests should cover normal rotation, deleting the current destination, all destinations quiesced, and overloaded destinations in the rotation.
