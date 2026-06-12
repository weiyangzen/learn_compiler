# Research: sources/linux/net/netfilter/ipvs/ip_vs_lblc.c

## Purpose

`ip_vs_lblc.c` implements the locality-based least-connection scheduler named `lblc`. It caches a mapping from destination IP address to a selected real server, using weighted least-connection only when no cache entry exists or the cached server becomes unsuitable.

## Important APIs/Data Structures

- `struct ip_vs_lblc_entry` maps a destination IP address to one `struct ip_vs_dest` and records `lastuse`.
- `struct ip_vs_lblc_table` owns the hash buckets, entry count, expiration timer, rover cursor, max size, and back pointer to the service.
- `ip_vs_lblc_get()`, `ip_vs_lblc_new()`, `ip_vs_lblc_del()`, and `ip_vs_lblc_flush()` manage cache entries.
- `ip_vs_lblc_check_expire()` and `ip_vs_lblc_full_check()` perform periodic garbage collection.
- The per-netns sysctl `lblc_expiration` controls full-entry expiration when `CONFIG_SYSCTL` is enabled.

## Control Flow

On service initialization, the scheduler allocates the table, initializes buckets, sets the maximum entry count to `IP_VS_LBLC_TAB_SIZE * 16`, and starts a periodic timer. Scheduling first looks for a cache entry keyed by `iph->daddr`. If it finds one, it refreshes `lastuse` and reuses the cached destination when it is available, has positive weight, and is not overloaded according to the LBLC heuristic. Otherwise it runs weighted least-connection, returns the chosen destination, and inserts or updates the cache under `svc->sched_lock`.

The timer performs a full expiration every `COUNT_FOR_FULL_EXPIRATION` cycles, or partial cleanup when entry count exceeds `max_size`. Cleanup shuts down the timer, marks the table dead, removes entries, and frees the table through RCU.

## Dependencies

- Uses kernel timers, jiffies, hlist, hash helpers, sysctl registration, and RCU.
- Depends on IPVS destination reference management through `ip_vs_dest_hold()` and `ip_vs_dest_put_and_free()`.
- Uses IPVS weighted least-connection helpers and destination availability flags.

## Integration Points

- Registers per-network sysctl state under `net/ipv4/vs` when sysctl support is enabled.
- Registers scheduler callbacks `init_service`, `done_service`, and `schedule`.
- Module cleanup unregisters the scheduler and per-netns subsystem, then waits with `rcu_barrier()` for deferred entry frees.

## Risks

- Cache entries can retain destination references until timer or service cleanup, so expiration must keep pace with churn.
- The scheduler updates `lastuse` while holding only the RCU read-side protection expected by the caller; this is a deliberate atomicity tradeoff.
- Expiration and insertion depend on `svc->sched_lock`; missing that lock in future changes could corrupt hlist state.
- If allocation of a cache entry fails, the scheduler still returns the chosen destination without recording affinity.

## Test/Build Signals

- Builds as the `lblc` scheduler module, with optional sysctl support.
- Tests should verify destination-IP affinity, remapping when cached destinations overload or become unavailable, sysctl expiration behavior, and timer cleanup on service deletion.
- Runtime signals include scheduler registration logs, debug mapping output, and `lblc_expiration` sysctl visibility.
