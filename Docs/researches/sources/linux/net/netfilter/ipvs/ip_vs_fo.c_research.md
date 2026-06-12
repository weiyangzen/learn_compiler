# Research: sources/linux/net/netfilter/ipvs/ip_vs_fo.c

## Purpose
`ip_vs_fo.c` implements the IPVS weighted failover scheduler named `fo`. It selects the available destination with the highest current weight and sends all scheduled traffic to that server until a higher-weight or non-overloaded destination becomes preferable.

## Important APIs and Data Structures
- `ip_vs_fo_schedule()` is the scheduler callback. It scans `svc->destinations` under RCU, tracks the highest observed positive weight, skips destinations marked `IP_VS_DEST_F_OVERLOAD`, and returns the best destination.
- `ip_vs_fo_scheduler` is the registered `struct ip_vs_scheduler` with name `fo`, module owner, refcount, scheduler list node, and schedule callback.
- `ip_vs_fo_init()` and `ip_vs_fo_cleanup()` register and unregister the scheduler module.

## Control Flow
Module initialization registers the scheduler through `register_ip_vs_scheduler()`. When IPVS schedules a new connection for a service configured with `fo`, the core invokes `ip_vs_fo_schedule()`. The function walks every destination in the service list, compares `atomic_read(&dest->weight)` against the current highest weight, ignores overloaded destinations, and returns the highest-weight destination if found. If none qualifies, it emits an IPVS scheduler error and returns `NULL`. Module exit unregisters the scheduler and waits for RCU readers with `synchronize_rcu()`.

## Dependencies
This file depends on the IPVS scheduler API, RCU-protected destination lists, destination weight and overload flags, module registration, and debug/error helpers in `<net/ip_vs.h>`.

## Integration Points
`ip_vs_ctl.c` binds this scheduler to services whose scheduler name is `fo`, and `ip_vs_core.c` calls its `schedule` callback when creating new connections. Destination add, update, and delete operations do not need scheduler-private state because the scheduler always scans the current service destination list.

## Risks
This scheduler ignores active connection count, inactive connection count, lower/upper thresholds except for the overload flag, and service locality; all traffic can concentrate on one destination. Destinations with weight zero are naturally ignored because the initial highest weight is zero and selection requires a greater value. Ties keep the first highest-weight destination encountered. The scheduler relies on other IPVS control paths to set `IP_VS_DEST_F_OVERLOAD` and maintain RCU-safe destination list traversal.

## Test and Build Signals
Build as an IPVS scheduler module and verify registration under name `fo`. Runtime tests should configure multiple destinations with different weights, verify selection of the highest weight, set the highest-weight destination overloaded and confirm failover to the next candidate, set all weights to zero or all destinations overloaded and confirm no destination is returned, and remove the scheduler module while services are not using it to verify unregister/RCU cleanup.
