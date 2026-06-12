# Research: sources/linux/net/ipv4/netfilter/nft_dup_ipv4.c

## Purpose
This file implements the IPv4 nftables `dup` expression. The expression duplicates the current packet to a gateway address and optionally an output interface while allowing normal rule evaluation to continue.

## Important APIs and data structures
- `struct nft_dup_ipv4` stores source register indexes for the gateway address and optional output interface.
- `nft_dup_ipv4_eval()` reads register values and calls `nf_dup_ipv4()`.
- `nft_dup_ipv4_init()` validates and records register loads from netlink attributes.
- `nft_dup_ipv4_dump()` serializes expression state back to netlink.
- `nft_dup_ipv4_type` registers the expression for `NFPROTO_IPV4` with name `dup`.

## Control flow
Initialization requires `NFTA_DUP_SREG_ADDR`, parses it as an IPv4 address-sized register load, and optionally parses `NFTA_DUP_SREG_DEV` as an integer register. Evaluation converts the address register to `struct in_addr`, chooses `-1` when no device register was configured, and calls `nf_dup_ipv4()` with the nft net namespace, skb, hook, gateway, and output interface.

## Dependencies
The expression depends on nftables core register parsing/dumping, netlink attribute policy handling, and the IPv4 packet duplication helper in `net/netfilter/ipv4/nf_dup_ipv4.h`.

## Integration points
Module load registers `nft_dup_ipv4_type` via `nft_register_expr()`, and unload unregisters it. The alias `MODULE_ALIAS_NFT_AF_EXPR(AF_INET, "dup")` supports nftables autoloading for IPv4 `dup` expressions.

## Risks
The expression trusts that configured registers contain values of the parsed size at evaluation time. A missing gateway register is rejected, but an absent device register intentionally means no fixed output interface. Failures in `nf_dup_ipv4()` are not surfaced through the nft verdict path.

## Test and build signals
Build signals are successful module compilation and nft expression registration. Runtime checks should cover netlink init rejection without `NFTA_DUP_SREG_ADDR`, dump symmetry for configured registers, packet duplication with and without output interface, and autoload through nftables IPv4 `dup` rules.
