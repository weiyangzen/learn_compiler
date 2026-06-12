# Research: sources/linux/include/net/netns/mctp.h

## Purpose
Defines MCTP per-network-namespace routing, socket binding, tag allocation, default network, and neighbor state.

## Important APIs/Data Structures
`struct netns_mctp` stores routes, bind mutex and hash table, key spinlock and hlist, default network id, neighbor mutex, and neighbor list. `mctp_bind_hash()` hashes type, local EID, and peer EID into the bind table.

## Control Flow
Route updates happen under RTNL and are RCU-freed. Bind operations update the hash under `bind_lock`, while receive paths read under RCU. Tag keys can be read/updated in atomic contexts under `keys_lock`. Neighbor changes use `neigh_lock`.

## Dependencies
Depends on Linux hash/hashtable helpers, mutexes, spinlocks, RCU conventions, and MCTP address/type fields.

## Integration Points
Embedded in `struct net` for MCTP sockets, packet receive demultiplexing, route lookup, tag tracking, and neighbor management.

## Risks
Different lists have different locking domains; mixing RTNL, mutex, spinlock, and RCU rules can race. Specific binds also create wildcard entries, so hash and lookup rules must stay consistent.

## Test/Build Signals
Runtime signals include correct socket delivery by bind hash, route updates visible under RCU, tag allocation cleanup after grace periods, and neighbor list updates.
