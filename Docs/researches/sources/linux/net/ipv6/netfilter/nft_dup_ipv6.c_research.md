# Research: sources/linux/net/ipv6/netfilter/nft_dup_ipv6.c

## Purpose
This file implements the IPv6 nftables `dup` expression. It reads an IPv6 gateway address and optional output interface from nft registers and duplicates the current packet through the IPv6 duplication helper.

## Important APIs/Data Structures
`struct nft_dup_ipv6` stores source register indexes for the gateway address and output device. `nft_dup_ipv6_type` registers expression name `dup` for `NFPROTO_IPV6`. `nft_dup_ipv6_ops` provides eval, init, and dump operations.

## Control Flow
Expression init requires `NFTA_DUP_SREG_ADDR`, parses it as an `in6_addr` register load, and optionally parses `NFTA_DUP_SREG_DEV` as an integer register load. Evaluation fetches the gateway address from `regs->data`, fetches the output interface or uses `-1`, and calls `nf_dup_ipv6()`. Dump serializes the configured registers back to netlink attributes.

## Dependencies
It depends on nftables expression registration and register parsing/dumping, netlink attribute policy handling, and the exported IPv6 duplication helper from `nf_dup_ipv6.c`.

## Integration Points
The module exposes `MODULE_ALIAS_NFT_AF_EXPR(AF_INET6, "dup")`, allowing nftables to autoload it for IPv6 `dup` rules. Runtime integration is through the nft expression evaluator.

## Risks
Register size validation is delegated to nft register parsing. Evaluation assumes the configured registers contain an IPv6 address and optional interface integer of the expected size. Duplication is best-effort; `nf_dup_ipv6()` may skip sending on allocation or route failure without changing the nft verdict.

## Test/Build Signals
Signals include nft expression registration, netlink init rejection when the address register is absent, successful rule dump, duplicated packets for IPv6 nft `dup to` rules, and optional output-interface behavior.
