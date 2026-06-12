# Research: sources/linux/include/net/netfilter/nf_conntrack_expect.h

## Purpose
This header defines conntrack expectations, which describe related future connections such as helper-negotiated data channels.

## Important APIs and Data Structures
`struct nf_conntrack_expect` stores hash/link nodes, master conntrack, expected tuple and mask, saved original tuple, class, helper name, flags, timeout, zone/direction data, and optional expectation function. Policies specify names, max expected entries, and timeouts. APIs initialize/finalize expectation tables, allocate/find/get/put expectations, initialize tuple masks, insert related expectations with reporting, unlink/remove expectations, iterate/destroy expectations, and handle per-net init/fini.

## Control Flow
A helper allocates an expectation from a master conntrack, initializes the expected tuple/mask and class, and calls `nf_ct_expect_related()`. Incoming packets are matched against expectation hashes and can become RELATED conntracks. Expectations expire by timer or are removed when the master/helper is destroyed.

## Dependencies
It depends on conntrack tuples, zones, timers, RCU/hlist, helpers, per-net state, and event reporting.

## Integration Points
It integrates conntrack helpers, NAT helpers, protocol-specific control channels, and event notification.

## Risks
Expectation tuple masks and zones must be precise or unrelated traffic may be classified as RELATED. Timer/refcount/master lifetime bugs can leak expectations or dereference freed helpers.

## Test and Build Signals
Build signals are conntrack expectation/helper builds. Runtime signals include helpers creating expectations, related flows matching them, expectation limits enforced, events reported, and cleanup on master destruction.
