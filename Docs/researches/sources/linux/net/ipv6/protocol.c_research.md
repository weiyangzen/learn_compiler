# Research: sources/linux/net/ipv6/protocol.c

## Purpose
This file owns the IPv6 protocol and offload dispatch tables. It provides registration and unregistration helpers for protocol handlers and GSO/GRO offload handlers indexed by IPv6 next-header number.

## Important APIs/Data Structures
When IPv6 is enabled, `inet6_protos[MAX_INET_PROTOS]` stores RCU-protected `struct inet6_protocol` handler pointers. `inet6_offloads[MAX_INET_PROTOS]` stores RCU-protected `struct net_offload` pointers. Exported APIs are `inet6_add_protocol()`, `inet6_del_protocol()`, `inet6_add_offload()`, and `inet6_del_offload()`.

## Control Flow
Add functions use `cmpxchg()` to install a handler only if the slot is currently NULL, returning 0 on success and -1 if occupied. Delete functions use `cmpxchg()` to clear a slot only if it still points to the expected handler, then call `synchronize_net()` before returning so readers have drained.

## Dependencies
It depends on RCU publication semantics, `cmpxchg()` atomic pointer replacement, netdevice/network synchronization through `synchronize_net()`, and protocol/offload type definitions from `net/protocol.h`.

## Integration Points
IPv6 protocol modules such as fragment handling register their `inet6_protocol` handlers here. Offload providers register GSO/GRO handlers through the offload table. The IPv6 receive and offload paths read these arrays.

## Risks
Only one handler can own a protocol number at a time. Callers must pass the exact pointer to unregister. Missing `synchronize_net()` would risk use-after-free by packet path readers, so preserving it is important when changing unregister behavior.

## Test/Build Signals
Signals include successful registration of fragment, ICMPv6, TCP/UDP, or offload handlers, duplicate registration returning failure, unregister failure for mismatched pointers, and no packet-path use-after-free after module removal.
