# Research: sources/linux/security/selinux/include/netnode.h

## Purpose
`netnode.h` declares the SELinux network-node SID cache interface. It maps IPv4/IPv6 addresses to SIDs so packet checks can avoid repeated policy lookups.

## Important APIs/Data Structures
The APIs are `sel_netnode_flush()` and `sel_netnode_sid(const void *addr, u16 family, u32 *sid)`. The related object structure is `struct netnode_security_struct` in `objsec.h`, which stores IPv4 or IPv6 address, address family, and SID.

## Control Flow
Network hooks ask `sel_netnode_sid()` for a node SID based on address bytes and family. Cache entries are invalidated through `sel_netnode_flush()` when policy changes.

## Dependencies
The header depends on `<linux/types.h>` for integer types and uses caller-provided address storage.

## Integration Points
`hooks.c` integrates node SIDs into IPv4/IPv6 packet parsing and socket bind/connect/send/receive checks. AVC reset callback code flushes this cache together with network interface and port caches.

## Risks
The untyped `const void *addr` requires callers to pass an address layout matching `family`. IPv6 and IPv4 paths must avoid byte-order mistakes. Stale entries after policy reload would cause incorrect packet decisions.

## Test/Build Signals
Signals include network AVCs involving `node` class permissions, IPv4 and IPv6 policy tests, policy reload cache flushing, and packet path tests under high packet rates.
