# Research: sources/linux/net/netfilter/ipvs/ip_vs_ovf.c

## Purpose

`ip_vs_ovf.c` implements the overflow-connection scheduler named `ovf`. It keeps assigning traffic to the highest-weight eligible destination until active connections exceed that destination's weight, then overflows to lower-weight eligible nodes.

## Important APIs/Data Structures

- `ip_vs_ovf_schedule()` is the scheduler callback.
- `ip_vs_ovf_scheduler` registers the module as `ovf`.
- Destination `weight`, `activeconns`, and `IP_VS_DEST_F_OVERLOAD` drive eligibility and ranking.

## Control Flow

The scheduler walks all destinations. It skips overloaded destinations, zero-weight destinations, and destinations whose active connection count is greater than their weight. Among the remaining destinations it selects the one with the highest weight. It returns the selected destination or reports no destination available.

## Dependencies

- Uses IPVS scheduler and destination APIs from `<net/ip_vs.h>`.
- Uses atomic reads of weight and active connection counters.
- Uses the common scheduler registry for module lifecycle.

## Integration Points

- Services configured with scheduler `ovf` use this callback for new flows.
- Destination weight acts both as priority and active-connection capacity threshold.
- Debug output uses standard IPVS address formatting.

## Risks

- The file notes that the scheduler may not fit UDP well because it only uses active connections.
- A destination with `activeconns == weight` is still eligible because the skip condition is `activeconns > weight`.
- High-weight nodes can dominate until they overflow, which is intentional but less smooth than weighted round-robin or weighted least-connection.

## Test/Build Signals

- Builds as the `ovf` scheduler module.
- Runtime tests should verify highest-weight preference, overflow once active connections exceed weight, and skipping of zero-weight/overloaded destinations.
- Debug messages report selected server, active connection count, and weight.
