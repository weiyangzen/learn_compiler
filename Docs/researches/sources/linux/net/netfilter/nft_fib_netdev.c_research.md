# Research: sources/linux/net/netfilter/nft_fib_netdev.c

## Purpose
`nft_fib_netdev.c` registers the netdev-family `fib` expression and dispatches FIB queries based on the skb Ethernet protocol.

## Important APIs/data structures
It uses `struct nft_fib` private data, shared generic FIB helpers, and local `nft_fib_netdev_eval()`.

## Control flow
Evaluation reads `pkt->skb->protocol`. IPv4 packets call IPv4 FIB result or addrtype evaluators. IPv6 packets first require `ipv6_mod_enabled()`, then call IPv6 evaluators. Unsupported protocols or disabled IPv6 produce `NFT_BREAK`.

## Dependencies
The file depends on nf_tables netdev support, `nft_fib.h`, Ethernet protocol constants, and IPv6 module availability checks.

## Integration points
It registers expression name `fib` for `NFPROTO_NETDEV` with alias `MODULE_ALIAS_NFT_AF_EXPR(5, "fib")`, reusing `nft_fib_init()`, `nft_fib_dump()`, and `nft_fib_validate()`.

## Risks
Netdev rules see Ethernet protocols directly, so pkt family cannot be used for dispatch. IPv6 behavior changes if IPv6 support is disabled at runtime. Unsupported traffic breaks the current rule rather than dropping.

## Test/build signals
Runtime tests should cover netdev ingress/egress IPv4 and IPv6 packets, unsupported L2 protocols, disabled IPv6 behavior, and generic FIB hook validation. Build should register the netdev `fib` expression.
