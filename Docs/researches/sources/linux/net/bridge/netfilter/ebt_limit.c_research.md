# Research: sources/linux/net/bridge/netfilter/ebt_limit.c

## Purpose
This file implements the legacy ebtables `limit` match, a token-bucket rate limiter for bridge rules.

## Important APIs/data structures
The module registers `struct xt_match ebt_limit_mt_reg` and consumes mutable `struct ebt_limit_info`. State fields include `prev`, `credit`, `credit_cap`, and `cost`. `limit_lock` serializes token updates across CPUs.

## Control flow
Rule validation converts userspace average and burst values into jiffy-based credits, rejects zero burst and overflow, and initializes the token bucket. Packet matching updates credits according to elapsed jiffies, caps them, consumes `cost` when enough credit is available, and returns false when the rule is rate limited.

## Dependencies
It depends on xtables, bridge ebtables, jiffies, spinlocks, and UAPI `ebt_limit.h`. Compat builds define a 32-bit layout for userspace-visible fields.

## Integration points
It is built by `CONFIG_BRIDGE_EBT_LIMIT` and can be used in legacy ebtables rules to limit subsequent target/watch behavior.

## Risks
This matcher mutates rule state, so locking and usersize must keep internal fields out of userspace replacement comparisons. Credit conversion must avoid integer overflow. Global locking is simple but can be a contention point for heavily hit rules.

## Test/build signals
Build with `CONFIG_BRIDGE_EBT_LIMIT` and optionally xtables compat. Runtime checks should confirm accepted rates, burst behavior, overflow rejection, compat rule loading, and concurrent packet handling under load.
