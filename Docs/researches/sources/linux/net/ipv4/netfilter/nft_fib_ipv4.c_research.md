# Research: sources/linux/net/ipv4/netfilter/nft_fib_ipv4.c

## Purpose
This file implements IPv4 nftables `fib` expression support. It performs IPv4 route/address-type lookups from packet fields and stores either an output interface result, output interface name, or address type in nft registers.

## Important APIs and data structures
- `nft_fib4_eval_type()` computes IPv4 address type using `inet_dev_addr_type()` or `inet_addr_type_dev_table()`.
- `nft_fib4_eval()` performs route lookup with `fib_lookup()` and stores the selected device through `nft_fib_store_result()`.
- `struct nft_fib` is the shared nftables private data parsed by `nft_fib_init()`.
- `nft_fib4_select_ops()` chooses between address-type and route-result operations based on `NFTA_FIB_RESULT`.

## Control flow
For address-type results, evaluation reads the IPv4 header from the skb, selects source or destination address based on flags, optionally uses input or output device context, and writes the address type. For route results, it first handles cases where `nft_fib_can_skip()` can directly use the input device. Otherwise it builds a `flowi4` with protocol, UID, mark, DSCP, l3mdev context, and source/destination selected from nft flags. It handles zeronet source with broadcast or local multicast destination specially. A failed `fib_lookup()` leaves result zero. Successful lookups ignore unexpected local results, optionally verify that a requested interface is used by the route, and store the resulting device.

## Dependencies
The file depends on nftables core, shared nft fib helpers, skb-safe IPv4 header access, IPv4 address classification, l3mdev helpers, `fib_lookup()`, route result structures, and FIB next-hop device matching.

## Integration points
`nft_fib4_eval_type()` and `nft_fib4_eval()` are exported GPL symbols for shared nft fib code paths. Module initialization registers the IPv4 `fib` expression type with nftables, using common policies, init, dump, and validate helpers.

## Risks
Incorrect flag combinations can cause route lookups with the wrong source/destination perspective, especially in forward-hook reverse-path checks. Missing packet headers break rule evaluation with `NFT_BREAK`. Interface-constrained lookups intentionally do not set `flowi4_oif`; they post-filter the route, so changes to FIB semantics or multipath device matching can affect results.

## Test and build signals
Build with nft fib IPv4 support should register `fib` for family `NFPROTO_IPV4`. Runtime checks should include address-type lookups, source and destination route lookups, mark-sensitive lookups, iif/oif constrained rules, forward-hook reverse lookups, l3mdev behavior, malformed skb header handling, and nft dump/init validation for supported result types.
