# Research: sources/linux/include/net/netns/mpls.h

## Purpose
Defines MPLS per-network-namespace forwarding state and sysctl storage.

## Important APIs/Data Structures
`struct netns_mpls` stores TTL propagation, default TTL, platform label count, RCU platform-label route array, platform mutex, sequence counter tied to the mutex, and sysctl header.

## Control Flow
Control paths resize or update platform label routes under the mutex and sequence counter, while datapaths read platform labels through RCU. Sysctl changes adjust TTL behavior.

## Dependencies
Depends on MPLS route objects, RCU pointers, mutexes, seqcount-mutex support, and sysctl headers.

## Integration Points
Embedded in `struct net` for MPLS route lookup and per-namespace TTL/sysctl policy.

## Risks
The platform label array is double-RCU-qualified and must be replaced carefully. Sequence counter and mutex must wrap updates so readers can detect changes.

## Test/Build Signals
Runtime signals include MPLS label lookup, sysctl-driven TTL behavior, route array resizing, and clean sysctl teardown.
