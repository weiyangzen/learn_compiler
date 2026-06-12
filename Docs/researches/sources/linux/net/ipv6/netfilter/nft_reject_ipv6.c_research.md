# Research: sources/linux/net/ipv6/netfilter/nft_reject_ipv6.c

## Purpose
This file implements the IPv6 nftables `reject` expression. It translates nft reject configuration into IPv6 ICMP unreachable or TCP reset generation and then drops the original packet.

## Important APIs/Data Structures
`nft_reject_ipv6_type` registers expression name `reject` for `NFPROTO_IPV6`. The expression private data is the generic `struct nft_reject`, which contains reject type and ICMP code. `nft_reject_ipv6_ops` uses generic reject init, dump, and validate helpers with an IPv6-specific evaluator.

## Control Flow
During evaluation, the code switches on `priv->type`. `NFT_REJECT_ICMP_UNREACH` calls `nf_send_unreach6()` with the configured ICMPv6 code and current hook. `NFT_REJECT_TCP_RST` calls `nf_send_reset6()` with the nft packet socket and hook. Any reject action then sets `regs->verdict.code = NF_DROP`.

## Dependencies
It depends on nftables expression infrastructure, generic nft reject validation, and IPv6 reject core helpers from `nf_reject_ipv6.c`.

## Integration Points
The module autoload alias exposes IPv6 nft `reject`. It integrates with nftables packet evaluation and uses the lower-level reject core for actual packet generation, routing, and checksum work.

## Risks
Unsupported reject types fall through to a plain drop, relying on validation to prevent invalid configurations. Reject packet generation is best-effort; failure to send the reset/unreachable still drops the original packet.

## Test/Build Signals
Signals include successful nft expression registration, rule validation for IPv6 reject forms, TCP reject rules producing resets, ICMP unreachable reject rules producing configured codes, and original packet drop in all cases.
