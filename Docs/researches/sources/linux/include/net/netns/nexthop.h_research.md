# Research: sources/linux/include/net/netns/nexthop.h

## Purpose
Defines nexthop object state kept per network namespace.

## Important APIs/Data Structures
`struct netns_nexthop` contains an rb-tree of nexthops by id, a device hash, RTNL-protected sequence, last allocated id, and a blocking notifier chain.

## Control Flow
Control paths allocate ids, update the rb-tree and device hash under RTNL, increment sequence numbers, and notify subscribers through the blocking notifier chain.

## Dependencies
Depends on notifier chains, rbtrees, hlist heads, RTNL locking conventions, and netdevice-linked nexthop users.

## Integration Points
Embedded in `struct net` for routing nexthop management and notifications to FIB or driver consumers.

## Risks
Sequence and id allocation are RTNL-protected; updating outside that lock can race. Device hash entries must be removed when devices disappear.

## Test/Build Signals
Runtime signals include nexthop id allocation, lookup by id/device, sequence increments on changes, and notifier delivery.
