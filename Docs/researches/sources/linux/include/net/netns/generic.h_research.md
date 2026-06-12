# Research: sources/linux/include/net/netns/generic.h

## Purpose
Defines the generic per-network-namespace pointer array used by modules to attach private pernet state without changing `struct net` for each subsystem.

## Important APIs/Data Structures
`struct net_generic` contains length/RCU metadata overlaid with a flexible pointer array. `net_generic()` RCU-dereferences `net->gen` and returns the private pointer for a registered id. The header documents rules for `pernet_operations->id` and `size`.

## Control Flow
A subsystem registers pernet operations with an id and optional allocation size. During namespace lifetime, callers use `net_generic(net, id)` under an internal RCU read section to fetch stable private state.

## Dependencies
Depends on `struct net`, RCU, bug helpers, and pernet operation registration elsewhere.

## Integration Points
Used by nftables, SYNPROXY, and many modules that store per-net private state through an assigned id.

## Risks
The pointer must not change while the namespace is alive. Callers must use valid ids assigned by registration. Holding private references to the `net_generic` object itself is forbidden.

## Test/Build Signals
Runtime signals include pernet subsystems retrieving their private state by id and RCU-safe replacement of the generic pointer array during namespace growth.
