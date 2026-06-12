# Research: sources/linux/net/netfilter/ipvs/ip_vs_lc.c

## Purpose

`ip_vs_lc.c` implements the IPVS least-connection scheduler named `lc`. It chooses the available real server with the smallest connection overhead, using active connections weighted more heavily than inactive connections through `ip_vs_dest_conn_overhead()`.

## Important APIs/Data Structures

- `ip_vs_lc_schedule()` is the scheduler callback installed into `struct ip_vs_scheduler`.
- `ip_vs_lc_scheduler` registers the module under scheduler name `lc`.
- `struct ip_vs_service` supplies the RCU-protected `destinations` list.
- `struct ip_vs_dest` provides `flags`, `weight`, `activeconns`, `inactconns`, address, and port fields.

## Control Flow

On each scheduling request, `ip_vs_lc_schedule()` walks `svc->destinations` with `list_for_each_entry_rcu()`. It skips destinations marked `IP_VS_DEST_F_OVERLOAD` or with zero weight, computes each remaining destination's overhead, and retains the destination with the lowest value. If no destination survives filtering, it emits `ip_vs_scheduler_err()` and returns `NULL`; otherwise it returns the selected server.

Module initialization calls `register_ip_vs_scheduler()`. Cleanup unregisters the scheduler and calls `synchronize_rcu()` so any in-flight scheduler lookups finish before module exit.

## Dependencies

- Includes `<net/ip_vs.h>` for IPVS service, destination, scheduler, debug, and registration APIs.
- Depends on the scheduler core in `ip_vs_sched.c` for registration and error reporting.
- Relies on destination connection counters maintained by the IPVS connection core.

## Integration Points

- The scheduler is selected by services configured with scheduler name `lc`.
- The IPVS scheduling core invokes `ip_vs_lc_schedule()` through `svc->scheduler->schedule`.
- Destination overload and quiescing semantics are shared with other IPVS schedulers: overloaded or zero-weight destinations receive no new connections.

## Risks

- The algorithm is O(number of destinations) per new connection.
- It assumes destination counters reflect current load well enough; stale active/inactive counters would skew selection.
- Zero-weight destinations remain usable for existing connections but are skipped for new scheduling, so operator weight changes immediately affect placement.

## Test/Build Signals

- Builds when the least-connection scheduler module is selected in IPVS configuration.
- Runtime evidence includes module registration logs and `IP_VS_DBG_BUF()` messages showing the chosen server and counters.
- Functional tests should configure several real servers, vary active/inactive counters or live connection counts, and verify new connections choose the lowest-overhead non-overloaded positive-weight destination.
