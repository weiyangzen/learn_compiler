# Research: sources/linux/net/netfilter/ipvs/ip_vs_nq.c

## Purpose

`ip_vs_nq.c` implements the IPVS never-queue scheduler named `nq`. It immediately chooses an idle eligible server if one exists; otherwise it falls back to the shortest-expected-delay style weighted load comparison.

## Important APIs/Data Structures

- `ip_vs_nq_dest_overhead()` returns `activeconns + 1`, modeling the incoming job.
- `ip_vs_nq_schedule()` is the scheduler callback.
- `ip_vs_nq_scheduler` registers scheduler name `nq`.

## Control Flow

The scheduler scans the destination list, skipping overloaded and zero-weight destinations. If it finds a destination with zero active connections, it returns that destination immediately. Otherwise it tracks the candidate with the lowest `(activeconns + 1) / weight` value using cross multiplication. If no eligible destination exists, it reports a scheduler error and returns `NULL`.

## Dependencies

- Depends on `<net/ip_vs.h>` for IPVS service, destination, scheduler, debug, and registration APIs.
- Uses atomic destination weights and active connection counters.
- Uses shared scheduler registration and cleanup conventions.

## Integration Points

- IPVS services configured with scheduler `nq` invoke this module for new connection placement.
- Destination overload and weight updates are honored immediately.
- The algorithm is related to `ip_vs_sed.c` but has an early idle-server return path.

## Risks

- It only considers active connections, not inactive connections, so UDP or long-idle workloads may not map perfectly to real load.
- Linear scans occur for every new scheduled connection.
- Immediate idle-server selection can favor the first idle destination encountered in list order.

## Test/Build Signals

- Builds as the `nq` scheduler module.
- Debug output names selected servers and their overhead.
- Tests should verify idle-server preference, weighted fallback behavior when all servers are busy, and skipping of zero-weight or overloaded destinations.
