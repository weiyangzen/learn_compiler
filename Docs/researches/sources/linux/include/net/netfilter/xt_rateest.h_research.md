# Research: sources/linux/include/net/netfilter/xt_rateest.h

## Purpose
Defines the xtables rate estimator object shared between rate-estimation target and match code.

## Important APIs/Data Structures
`struct xt_rateest` stores synchronized basic stats and lock on the hot cache line, then refcount, hash-list node, name, estimator parameters, RCU head, and an RCU pointer to `net_rate_estimator` placed away from hot target fields. APIs `xt_rateest_lookup()` and `xt_rateest_put()` acquire and release named estimators per net namespace.

## Control Flow
A target updates byte/packet stats under the estimator lock; a match reads the associated `rate_est` for comparisons. Lookup obtains a named estimator object, and put releases it when rule references are removed.

## Dependencies
Depends on generic netlink statistics/estimator structures, spinlocks, RCU, interface-name length, and network namespaces.

## Integration Points
Used by xtables RATEEST target/match modules to share named traffic-rate estimators across rules.

## Risks
Hot-path layout is intentional; moving fields can hurt performance. Refcount and RCU teardown must protect estimators while matches read them. Names are bounded by `IFNAMSIZ`.

## Test/Build Signals
Runtime signals include stable named estimator lookup, updated basic stats, readable rate estimates, and clean object release after rule deletion.
