# Research: sources/linux/include/net/netfilter/nf_conntrack_timeout.h

## Purpose
This header defines per-connection timeout policy support for conntrack.

## Important APIs and Data Structures
`struct nf_ct_timeout` stores a named timeout object, L3/L4 protocol numbers, timeout data pointer, reference count, and RCU head. `struct nf_conn_timeout` is the conntrack extension pointing to a timeout object. Helpers find/add timeout extensions, look up timeout arrays, set/clear timeouts on a conntrack, destroy timeout state, and expose RCU timeout hooks.

## Control Flow
Users create or reference a timeout policy, attach it to a conntrack with `nf_ct_set_timeout()`, and packet/protocol code looks up per-state timeout values through the extension. When policies are removed, `nf_ct_untimeout()` detaches them from affected connections.

## Dependencies
It depends on conntrack extensions, L3/L4 protocol IDs, RCU, refcounts, net namespaces, and optional timeout configuration support.

## Integration Points
It integrates ctnetlink/nftables timeout policies with conntrack protocol timeout decisions.

## Risks
Policy reference counting and RCU hook lifetime are critical. A connection may lack a timeout extension, so protocol code must fall back to defaults.

## Test and Build Signals
Build signals include timeout support enabled and disabled configs. Runtime signals include custom timeout policies affecting flows, policy detach on deletion, and no stale policy references.
