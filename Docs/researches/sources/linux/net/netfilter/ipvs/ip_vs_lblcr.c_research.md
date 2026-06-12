# Research: sources/linux/net/netfilter/ipvs/ip_vs_lblcr.c

## Purpose

`ip_vs_lblcr.c` implements locality-based least-connection with replication, scheduler name `lblcr`. It maps each destination IP address to a set of real servers, chooses the least-loaded available server in the set, and can add or remove replicas over time.

## Important APIs/Data Structures

- `struct ip_vs_dest_set_elem` holds one destination reference inside a replicated set.
- `struct ip_vs_dest_set` tracks set size, last modification time, and the RCU list of destinations.
- `struct ip_vs_lblcr_entry` maps a destination IP address to a destination set and `lastuse`.
- `struct ip_vs_lblcr_table` owns the hash table, expiration timer, entry count, max size, rover, and dead flag.
- `ip_vs_dest_set_min()` and `ip_vs_dest_set_max()` select least- and most-loaded destinations inside a set.
- The `lblcr_expiration` sysctl controls cache entry expiration and replica shrink timing.

## Control Flow

Service initialization allocates the per-service table, initializes buckets, and starts the expiration timer. Scheduling first looks up an entry by packet destination address. For an existing entry, it refreshes `lastuse`, picks the least-loaded available destination in the set, and periodically removes the most-loaded destination if the set has more than one member and enough time has passed since the last modification. If the selected destination is missing or overloaded by the LBLC heuristic, the scheduler picks a global weighted least-connection destination and inserts it into the set.

If no entry exists, the scheduler chooses a weighted least-connection destination and creates a new entry containing that destination. Timer cleanup mirrors LBLC: full expiration periodically, partial cleanup when the table is too large, and RCU freeing for entries and set elements.

## Dependencies

- Uses IPVS destination reference APIs, scheduler core, timers, hlist/list RCU helpers, jiffies, hash helpers, and optional sysctls.
- Depends on `ip_vs_dest_conn_overhead()` for weighted load comparisons.
- Uses per-net namespace sysctl registration under `net/ipv4/vs`.

## Integration Points

- The scheduler registers service lifecycle and schedule callbacks under name `lblcr`.
- Per-netns initialization installs `lblcr_expiration` when `CONFIG_SYSCTL` is enabled.
- Cleanup unregisters both the scheduler and pernet subsystem and uses `rcu_barrier()` to drain deferred frees.

## Risks

- Set element allocation failures silently skip replication expansion and fall back to the selected destination.
- Correct reference lifetime relies on RCU callbacks for set elements and entries.
- Replica shrink decisions depend on `lastmod` and the same expiration knob used for stale entries.
- The table can hold many destination references under high destination-IP churn until garbage collection runs.

## Test/Build Signals

- Builds as the `lblcr` scheduler module with optional sysctl support.
- Tests should cover first mapping, replica addition under overload, least-loaded selection within a set, timed removal of the most-loaded replica, and stale entry expiration.
- Debug output reports selected real servers, destination-IP mappings, and set min/max decisions.
