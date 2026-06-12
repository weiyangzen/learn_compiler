# Research: sources/linux/include/linux/if_tunnel.h

## Purpose
This header provides kernel tunnel include glue and an RCU iteration helper for IP tunnel lists while importing tunnel UAPI definitions.

## Important APIs/Data Structures
The only local macro is `for_each_ip_tunnel_rcu(pos, start)`, which walks a tunnel list by repeatedly applying `rcu_dereference()` to `start` and each node's `next` pointer. The comment states tunnel hash tables are protected by RCU and RTNL.

## Control Flow
Consumers enter an RCU or RTNL-protected context, set a position variable, and iterate through linked tunnel entries using the macro until `NULL`.

## Dependencies
It includes IPv4, IPv6, tunnel UAPI, and u64 stats synchronization headers. The macro assumes tunnel nodes expose a `next` member compatible with RCU dereference.

## Integration Points
IP tunnel implementations and generic tunnel lookup/walk code use this macro to traverse tunnel hash/list buckets safely.

## Risks
The macro depends on correct external locking; using it outside RCU/RTNL protection can race with deletion. It is structurally coupled to a `next` field name.

## Test/Build Signals
Signals include tunnel driver builds, lockdep/RCU diagnostics during tunnel create/delete, and runtime tests for concurrent tunnel lookup and teardown.
