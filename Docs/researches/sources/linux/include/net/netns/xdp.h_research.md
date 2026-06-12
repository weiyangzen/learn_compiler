# Research: sources/linux/include/net/netns/xdp.h

## Purpose
Defines per-network-namespace XDP socket or object list state.

## Important APIs/Data Structures
`struct netns_xdp` stores a mutex and hlist.

## Control Flow
Control paths add/remove XDP namespace objects under the mutex; users iterate the hlist according to XDP subsystem rules.

## Dependencies
Depends on mutexes, hlist heads, and basic types.

## Integration Points
Embedded in `struct net` for XDP-related namespace bookkeeping.

## Risks
The hlist has no embedded RCU annotation here, so users must follow the lock discipline associated with `lock` unless implementation code layers additional rules.

## Test/Build Signals
Runtime signals include safe add/remove/list behavior for XDP namespace objects and cleanup on namespace teardown.
