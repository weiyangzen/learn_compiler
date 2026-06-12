# Research: sources/linux/include/net/inetpeer.h

## Purpose
Defines the INET peer cache, which stores persistent per-peer metrics and rate-limit state for IPv4 and IPv6 destinations.

## Important APIs/Data Structures
`struct inetpeer_addr` stores either an IPv4 key with VIF or IPv6 address plus family. `struct inet_peer` contains rb-tree node, destination key, route metrics, ICMP rate-limit tokens, redirect count, fragment reception ID or RCU head, deletion time, and refcount. `struct inet_peer_base` owns the rb-root, seqlock, and total count. Helpers set/get v4/v6 addresses and compare keys.

## Control Flow
Subsystems initialize a peer base, look up or create peers with `inet_getpeer()`, use/update metrics or rate-limit state, release refs with `inet_putpeer()`, and invalidate trees when needed. `inet_peer_xrlim_allow()` checks peer-based transmit rate limiting.

## Dependencies
Depends on types, init annotations, jiffies, spinlocks, rtnetlink metrics, IPv6 addresses, atomics, rbtrees, seqlocks, refcounts, and RCU.

## Integration Points
Used by routing metrics, ICMP rate limiting, redirect tracking, and fragment ID/rid state for peers across IPv4 and IPv6.

## Risks
Once refcount reaches zero and deletion is queued, the `rid` storage is reused as `rcu_head`; accessing it after release is invalid. Address comparison treats IPv4 and IPv6 key lengths differently and assumes family is set correctly.

## Test/Build Signals
Signals include peer lookup/refcount tests, metrics persistence, ICMP rate-limit behavior, tree invalidation, IPv4 VIF-specific keys, IPv6 key comparisons, and RCU teardown checks.
