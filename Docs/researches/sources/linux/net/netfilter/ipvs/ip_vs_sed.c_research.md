# Research: sources/linux/net/netfilter/ipvs/ip_vs_sed.c

## Purpose

`ip_vs_sed.c` implements the shortest expected delay scheduler named `sed`. It chooses the destination minimizing `(active_connections + 1) / weight`, explicitly accounting for the new connection being scheduled.

## Important APIs/Data Structures

- `ip_vs_sed_dest_overhead()` computes `activeconns + 1`.
- `ip_vs_sed_schedule()` performs weighted comparison.
- `ip_vs_sed_scheduler` registers the scheduler as `sed`.

## Control Flow

Scheduling finds the first non-overloaded positive-weight destination as the initial candidate. It then scans the rest of the list and replaces the candidate when cross multiplication shows a lower expected delay. The selected destination is returned and logged. If no destination is eligible, the function reports a scheduler error and returns `NULL`.

## Dependencies

- Uses IPVS destination lists, atomics, debug helpers, and scheduler registration from `<net/ip_vs.h>`.
- Relies on the IPVS connection core to maintain active connection counters.
- Uses integer cross multiplication because floating point is unavailable in kernel code.

## Integration Points

- Services using scheduler name `sed` reach this callback through `ip_vs_schedule()`.
- Destination weight represents fixed service rate for the expected-delay formula.
- Module lifecycle is integrated through `register_ip_vs_scheduler()` and `unregister_ip_vs_scheduler()`.

## Risks

- The scheduler ignores inactive connection counts.
- Per-connection scheduling cost is linear in destination count.
- Concurrent weight/counter changes mean each decision is based on a moving set of atomic reads.

## Test/Build Signals

- Builds as the `sed` scheduler module.
- Runtime debug output includes selected destination, active count, weight, and overhead.
- Tests should compare SED decisions against expected `(active + 1) / weight` ordering and verify no eligible destination returns `NULL`.
