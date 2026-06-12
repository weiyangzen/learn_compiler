# Research: sources/linux/include/net/netfilter/nf_queue.h

## Purpose
Defines the internal representation and helper API for queuing packets from netfilter hooks to a userspace queue handler, including queue entry lifetime, route reroute storage, handler registration, and queue-balance hashing.

## Important APIs/Data Structures
`struct nf_queue_entry` stores list/hash nodes, skb, skb device, queue id, hook index, bridge physical devices when enabled, hook state, unconfirmed conntrack marker, entry size, and trailing route-key storage. `struct nf_queue_handler` supplies `outfn()` and `nf_hook_drop()` callbacks. APIs register/unregister handlers, acquire references for queued entries, free entries, compute queue hashes, and call `nf_queue()`.

## Control Flow
A netfilter rule returns a queue verdict; `nf_queue()` packages skb and hook state into an entry, selects a queue number possibly by hashed flow tuple, and calls the registered handler. Userspace or handler disposition later resumes, drops, or frees the entry after reference validation.

## Dependencies
Depends on IP/IPv6 header layouts, jhash, netfilter hook state, rhashtable nodes, sk_buffs, bridge netfilter conditionals, and route-key storage defined by users outside the header.

## Integration Points
Connects netfilter core to NFQUEUE-like userspace queue modules. Bridge hooks can preserve physical ingress/egress devices. Conntrack integration tracks whether queued entries refer to unconfirmed state.

## Risks
Queue hashing must tolerate fragmented or non-IP packets and should remain stable across queue-balance ranges. Entry lifetime is sensitive because sk_buffs and device references cross userspace latency. The reroute tail area relies on `size` and pointer arithmetic, so allocation sizing must match saved route keys.

## Test/Build Signals
Build signals include bridge-netfilter variants. Runtime signals include correct queue selection for IPv4, IPv6, and bridge packets, no reference leaks during userspace delays, and proper drop callback invocation on namespace or handler teardown.
