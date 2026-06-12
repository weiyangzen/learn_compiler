# Research: sources/linux/net/netfilter/nft_redir.c

## Purpose
`nft_redir.c` implements the nftables `redir` NAT expression, redirecting packets to the local host with optional protocol/port range translation. It provides IPv4, IPv6, and inet family registrations when configured.

## Important APIs/Data Structures
`struct nft_redir` stores source registers for minimum and maximum protocol values plus NAT flags. `nft_redir_init()`, `nft_redir_eval()`, `nft_redir_dump()`, and `nft_redir_validate()` are shared by all family-specific ops. Runtime evaluation builds `struct nf_nat_range2` and calls `nf_nat_redirect_ipv4()` or `nf_nat_redirect_ipv6()`.

## Control Flow
Validation requires the chain to be a NAT chain and restricts hooks to prerouting and local output. Initialization optionally parses min/max protocol registers, defaults max to min when absent, marks `NF_NAT_RANGE_PROTO_SPECIFIED`, reads optional NAT flags, and obtains conntrack namespace references for the rule family. Evaluation fills a NAT range from stored flags and register values, dispatches by packet family, and writes the NAT verdict into `regs->verdict.code`. Destroy callbacks release family-specific conntrack namespace references.

## Dependencies
The file depends on nf_tables, nf_nat, nf_nat_redirect, conntrack namespace reference management, NAT hook validation, and IPv6/inet configuration macros.

## Integration Points
It registers `"redir"` expression types for `NFPROTO_IPV4`, optionally `NFPROTO_IPV6`, and optionally `NFPROTO_INET`. It integrates with the NAT chain type and with conntrack/NAT infrastructure to perform actual address/port rewriting.

## Risks
The local source assigns `priv->flags` from `NFTA_REDIR_FLAGS` after possibly OR-ing `NF_NAT_RANGE_PROTO_SPECIFIED`; if flags are supplied alongside registers, that assignment can overwrite the proto-specified bit in this snapshot. Family-specific registration and cleanup must remain symmetric on partial init failure. The expression is only valid in NAT chains and wrong hook placement must be rejected.

## Test/Build Signals
Build variants should include IPv4-only, IPv6, and inet configurations. Tests should cover redirect without ports, fixed port, port range, flag dumping, invalid hooks, non-NAT chains, conntrack namespace reference cleanup, and module init rollback if a later family registration fails.
