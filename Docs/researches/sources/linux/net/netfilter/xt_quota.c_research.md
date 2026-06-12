# Research: sources/linux/net/netfilter/xt_quota.c

## Purpose
`xt_quota.c` implements the `quota` match, a per-rule countdown byte quota.

## Important APIs/data structures
The match consumes `struct xt_quota_info` and stores mutable quota state in private rule memory protected by a lock. `quota_mt()` consumes quota based on `skb->len`; check and destroy functions allocate and free private state.

## Control flow
Rule insertion validates flags and initializes remaining quota from userspace. Packet matching locks the state, tests available quota, subtracts packet length when appropriate, unlocks, and returns the match result with configured inversion/grow semantics. Destroy releases state.

## Dependencies
Dependencies include x_tables, skbuff length metadata, locking, and allocation helpers.

## Integration points
Aliases `ipt_quota` and `ip6t_quota` expose the match. It is used for simple byte-budget filtering and logging policies.

## Risks
Quota state is mutable and shared across CPUs. Rule replacement resets the quota, so it is not persistent accounting. Large packets at the boundary define observable behavior.

## Test/build signals
Build requires xtables. Tests should cover initial quota, exact boundary consumption, over-quota behavior, inversion/grow flags, concurrent packet hits, and private state cleanup.
