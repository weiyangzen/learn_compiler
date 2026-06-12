# Research: sources/linux/net/netfilter/ipvs/ip_vs_sh.c

## Purpose

`ip_vs_sh.c` implements the source-hashing scheduler named `sh`. It maps a source address, optionally with a source port, through a fixed per-service bucket table to a destination, preserving affinity for cache and similar deployments.

## Important APIs/Data Structures

- `struct ip_vs_sh_bucket` stores an RCU-protected destination pointer for one hash bucket.
- `struct ip_vs_sh_state` owns the fixed bucket array for a service.
- `ip_vs_sh_hashkey()` hashes IPv4 or folded IPv6 address plus optional port.
- `ip_vs_sh_reassign()` fills buckets according to the destination list and weights.
- `ip_vs_sh_get()` and `ip_vs_sh_get_fallback()` perform lookup with optional deterministic fallback.

## Control Flow

Service initialization allocates `ip_vs_sh_state` and calls `ip_vs_sh_reassign()`. Reassignment walks all buckets, drops any old destination reference, and assigns destinations from the service list. It repeats each destination according to its weight before moving to the next destination. Scheduling computes the hash address from packet direction, optionally reads a TCP/UDP/SCTP port, and then looks up the bucket. If fallback is enabled, unavailable selected destinations trigger a deterministic probe around the table.

Service cleanup flushes bucket destination references and releases the state with `kfree_rcu()`.

## Dependencies

- Uses `<net/ip_vs.h>` for scheduler state and IPVS helpers.
- Uses TCP, UDP, and SCTP header definitions for optional port extraction.
- Depends on RCU and IPVS destination reference helpers for safe bucket updates.

## Integration Points

- Services set scheduler flags `IP_VS_SVC_F_SCHED_SH_PORT` and `IP_VS_SVC_F_SCHED_SH_FALLBACK` to alter lookup behavior.
- Destination add, delete, and update callbacks rebuild the bucket table.
- The scheduler core registers and invokes this module under name `sh`.

## Risks

- Bucket filling uses current destination weights; zero or negative weight can distort table progression because reassignment advances by `atomic_read(&dest->weight)`.
- Without fallback, a hash bucket mapped to an unavailable destination returns no destination, which may be intended for cache-bypass deployments.
- Fixed table size controls distribution granularity.

## Test/Build Signals

- Builds as the `sh` scheduler module.
- Tests should verify deterministic same-source mapping, weight distribution across buckets, fallback selection, and port-sensitive hashing.
- Debug output reports bucket assignments and selected source-to-server mappings.
