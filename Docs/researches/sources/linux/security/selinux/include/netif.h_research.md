# Research: sources/linux/security/selinux/include/netif.h

## Purpose
`netif.h` declares the SELinux network-interface SID cache interface. Network devices do not carry SELinux security fields directly, so SELinux maintains a side table keyed by network namespace and interface index.

## Important APIs/Data Structures
The APIs are `sel_netif_flush()` and `sel_netif_sid(struct net *ns, int ifindex, u32 *sid)`. The related data structure is `struct netif_security_struct` in `objsec.h`, which stores namespace, ifindex, and SID.

## Control Flow
Callers request an interface SID through `sel_netif_sid()`, which is implemented outside this header as a cache lookup backed by policy. `sel_netif_flush()` invalidates cached mappings, especially after AVC/policy reset.

## Dependencies
The header depends on `<net/net_namespace.h>` for `struct net`.

## Integration Points
`hooks.c` uses interface SIDs in packet ingress/egress and socket/network permission checks. AVC reset callbacks in `hooks.c` call `sel_netif_flush()` along with netnode and netport flushes.

## Risks
Network namespace and ifindex reuse make cache invalidation important. Policy reload or device lifecycle changes can otherwise leave stale SIDs. Wildcard interface behavior is also policy-capability-sensitive in SELinux code outside this header.

## Test/Build Signals
Signals include network policy tests involving interface labels, namespace-specific interface checks, policy reload cache flushes, and packet AVCs showing expected `netif` decisions.
