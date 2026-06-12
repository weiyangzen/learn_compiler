# Research: sources/linux/include/linux/netfilter/nf_conntrack_amanda.h

## Purpose
`nf_conntrack_amanda.h` declares the NAT hook contract used by the AMANDA conntrack helper when it finds protocol payload that describes an expected related connection.

## Important APIs/Data Structures
- `nf_nat_amanda_hook_fn` is the NAT callback signature. It receives the skb, conntrack direction/info, protocol offset, payload match offset and length, and an expectation object.
- `nf_nat_amanda_hook` is an RCU-protected global function pointer published by the AMANDA NAT helper.

## Control Flow
The conntrack helper parses AMANDA control traffic and creates an `nf_conntrack_expect` for a related data connection. If NAT support is loaded, it dereferences `nf_nat_amanda_hook` under RCU and calls the hook to rewrite or adjust the matched payload and expectation. Without a hook, conntrack can still track expectations without NAT payload modification.

## Dependencies
The header depends on netfilter core declarations, `struct sk_buff`, and `net/netfilter/nf_conntrack_expect.h` for expectation objects. It uses `enum ip_conntrack_info` from netfilter/conntrack headers included through the dependency chain.

## Integration Points
It connects the AMANDA protocol conntrack helper to its optional NAT companion module. The shared callback avoids a hard module dependency while allowing NAT to participate in expectation setup.

## Risks
The hook pointer is RCU-protected, so callers must use RCU-safe dereference patterns. Match offsets and lengths refer into skb payload; stale offsets after skb modification can corrupt rewrites. NAT and conntrack modules must agree on expectation lifetime and direction semantics.

## Test/Build Signals
Build AMANDA conntrack with and without NAT. Runtime tests should exercise AMANDA control packets that create expectations, NAT-enabled payload rewrite paths, module load/unload ordering, and malformed payload offsets.
