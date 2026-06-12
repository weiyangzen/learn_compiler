# Research: sources/linux/net/netfilter/xt_RATEEST.c

## Purpose
`xt_RATEEST.c` implements the `RATEEST` target, maintaining named packet/byte rate estimators that other xtables matches can reference.

## Important APIs/Data Structures
Per-net `struct xt_rateest_net` owns a mutex and small hash table of `struct xt_rateest` entries. Each estimator has basic stats, estimator params, a spinlock, refcount, hash node, and RCU lifetime. The file exports `xt_rateest_lookup()` and `xt_rateest_put()`.

## Control Flow
Checkentry validates the estimator name, looks up an existing estimator, verifies interval/ewma parameters if provided, or allocates and starts a new generic estimator with `gen_new_estimator()`. Runtime updates byte and packet counters under the estimator spinlock. Destroy drops a reference, killing the estimator and freeing after RCU when the refcount reaches zero. Module init registers pernet state before targets.

## Dependencies
The file depends on x_tables, generic estimator APIs, gen_stats, jhash/random seed, net namespace generic storage, mutex/spinlock/RCU, and rtnetlink-related estimator definitions.

## Integration Points
The target registers for IPv4 and optional IPv6. Exported lookup/put functions allow rate-estimator match modules to share named estimator objects.

## Risks
Estimator names are fixed-size and hashed by full field size, so termination is enforced. Parameter mismatch on shared names rejects new rules. Refcount, RCU, and estimator timer teardown must stay coordinated.

## Test/Build Signals
Build with generic estimator support. Test estimator creation, shared-name matching and mismatching params, counter increments, exported lookup users, per-net isolation, RCU teardown, and IPv6 registration.
