# Research: sources/linux/net/ipv6/netfilter/nf_dup_ipv6.c

## Purpose
This file implements IPv6 packet duplication for netfilter users such as nftables `dup` and legacy TEE-like behavior. It clones a packet, routes the copy to a requested gateway/interface, and sends it through IPv6 local output without consuming the original packet.

## Important APIs/Data Structures
The exported API is `nf_dup_ipv6(struct net *net, struct sk_buff *skb, unsigned int hooknum, const struct in6_addr *gw, int oif)`. The internal helper `nf_dup_ipv6_route()` builds a `flowi6`, performs `ip6_route_output()`, and installs the resulting dst on the duplicate skb.

## Control Flow
`nf_dup_ipv6()` disables bottom halves, prevents recursion through `current->in_nf_duplicate`, copies the skb with `pskb_copy()`, clears or marks conntrack state as untracked when conntrack is enabled, decrements hop limit for PRE_ROUTING and LOCAL_IN duplicates, routes the copy, and sends it with `ip6_local_out()`. If route lookup fails, it frees the duplicate.

## Dependencies
It depends on IPv6 route lookup, `ip6_local_out()`, skb cloning/copying, per-task duplicate recursion state, and optional conntrack reset helpers.

## Integration Points
`nft_dup_ipv6.c` calls this function from the nftables expression evaluator. Other GPL netfilter modules can use the exported symbol. Duplicated packets reenter normal IPv6 LOCAL_OUT processing and therefore run through output hooks.

## Risks
Recursion prevention is critical because the duplicate can traverse netfilter again. The copy uses `GFP_ATOMIC`, so allocation failure silently skips duplication. Hop-limit decrement only occurs for inbound hook contexts; changes to hook usage must preserve forwarding-loop safety. Route lookup uses the gateway as known next hop and may fail for invalid or unreachable gateways.

## Test/Build Signals
Signals include successful module build, nftables `dup` rules producing a second packet, no conntrack association on the duplicate, no recursive duplication loops, correct hop-limit behavior for inbound-originated duplicates, and graceful behavior on route or allocation failure.
