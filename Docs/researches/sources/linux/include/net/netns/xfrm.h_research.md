# Research: sources/linux/include/net/netns/xfrm.h

## Purpose
Defines XFRM/IPsec per-network-namespace state for security associations, policies, hash tables, netlink socket, sysctls, dst ops, locks, and NAT keepalive work.

## Important APIs/Data Structures
`struct xfrm_policy_hash` stores RCU policy hash table and prefix-bit thresholds. `struct xfrm_policy_hthresh` stores work, seqlock, and IPv4/IPv6 threshold bits. `struct netns_xfrm` stores state lists and hash tables, per-CPU input cache, hash masks/counts/work, policy lists and hashes, counters, threshold state, inexact bins, RCU netlink socket and stash, sysctls, default policies, optional sysctl header, IPv4/IPv6 dst ops, spinlocks, seqcount spinlocks, config mutex, and NAT keepalive delayed work.

## Control Flow
Namespace initialization sets up SA/policy hashes, locks, dst ops, sysctls, and netlink socket state. XFRM lookup paths search state/policy tables, while control paths update tables and schedule hash resize work. Netlink events use the namespace socket, and delayed work sends NAT keepalives.

## Dependencies
Depends on lists, wait/workqueues, rhashtable types, XFRM UAPI constants, dst ops, sysctl, sockets, spinlocks, mutexes, seqcounts, per-CPU storage, and optional IPv6.

## Integration Points
Embedded in `struct net` for IPsec/XFRM state, policy lookup, netlink management, statistics, and routing dst behavior.

## Risks
XFRM has several concurrent hash tables and generation seqcounts; updates must synchronize readers precisely. Netlink socket is RCU-protected. Policy count indexing covers directions and subtypes, so array sizing must match `XFRM_POLICY_MAX * 2`.

## Test/Build Signals
Runtime signals include SA/policy lookup success, hash resize work, netlink event delivery, sysctl changes, NAT keepalive scheduling, and IPv4/IPv6 dst ops behavior.
