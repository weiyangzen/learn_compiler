# Research: sources/linux/net/netfilter/nft_reject_inet.c

## Purpose
`nft_reject_inet.c` implements the nftables `reject` expression for the inet family, dispatching at runtime to IPv4 or IPv6 reject generation while presenting one expression type to mixed-family inet tables.

## Important APIs/Data Structures
The expression private state is `struct nft_reject`. `nft_reject_inet_eval()` is the runtime entry point. It reuses shared `nft_reject_init()`, `nft_reject_dump()`, `nft_reject_policy`, and ICMPX mapping helpers from `nft_reject.c`. Registered ops are held in `nft_reject_inet_ops`.

## Control Flow
Evaluation branches on `nft_pf(pkt)`. IPv4 rejects call `nf_send_unreach()` for raw ICMP unreachable, `nf_send_reset()` for TCP reset, or `nf_send_unreach()` with `nft_reject_icmp_code()` for ICMPX. IPv6 rejects call `nf_send_unreach6()`, `nf_send_reset6()`, or `nf_send_unreach6()` with `nft_reject_icmpv6_code()`. All paths finish by setting `NF_DROP`. Validation allows local-in, forward, local-out, prerouting, and inet ingress hooks.

## Dependencies
The file depends on nf_tables, shared nft reject helpers, IPv4 `nf_reject`, IPv6 `nf_reject`, and inet-family packet metadata helpers.

## Integration Points
It registers the `reject` expression for `NFPROTO_INET` and aliases it with `MODULE_ALIAS_NFT_AF_EXPR(1, "reject")`. It is the mixed IPv4/IPv6 counterpart to family-specific reject modules and is selected by inet rulesets.

## Risks
Runtime behavior depends on `nft_pf(pkt)` being set correctly for inet packets. Unsupported or unexpected packet families fall through and are dropped without sending a reject response. TCP reset generation requires protocol-appropriate skb state and socket context, delegated to nf_reject helpers. Ingress support is broader than the common helper in `nft_reject.c`, so hook behavior must be tested against this file's validator.

## Test/Build Signals
Tests should cover IPv4 and IPv6 ICMP unreachable, ICMPX mapping, TCP reset, unsupported family drop behavior, allowed inet ingress usage, disallowed hooks, and module registration/unregistration.
