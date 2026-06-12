# Research: sources/linux/net/ipv4/netfilter/nft_reject_ipv4.c

## Purpose
This file implements the IPv4 nftables `reject` expression. It translates nft reject configuration into IPv4 TCP reset or ICMP unreachable emission, then drops the original packet.

## Important APIs and data structures
- `nft_reject_ipv4_eval()` is the expression evaluator.
- `struct nft_reject` stores the reject type and ICMP code parsed by shared nft reject code.
- `nf_send_unreach()` and `nf_send_reset()` provide the IPv4 packet emission logic.
- `nft_reject_ipv4_type` registers the expression for `NFPROTO_IPV4` with common reject policy/init/dump/validate helpers.

## Control flow
At evaluation time the expression reads `priv->type`. For `NFT_REJECT_ICMP_UNREACH`, it sends an ICMP destination-unreachable with the configured code. For `NFT_REJECT_TCP_RST`, it sends a TCP reset using the nft network namespace, optional socket, current skb, and hook. It always sets the verdict to `NF_DROP` after attempting the reject response.

## Dependencies
The file depends on nftables core expression handling, shared nft reject parsing/validation, and the IPv4 reject core from `nf_reject_ipv4.c`.

## Integration points
Module load registers the IPv4 `reject` expression via `nft_register_expr()`. The module alias `MODULE_ALIAS_NFT_AF_EXPR(AF_INET, "reject")` supports nftables autoloading.

## Risks
Reply emission can be suppressed by lower-level reject checks, such as bad checksums, fragments, RST packets, or missing routes, but the original packet is still dropped. The evaluator ignores unknown reject types after validation, so correctness relies on shared `nft_reject_validate()`.

## Test and build signals
Build signals include successful expression registration and linkage with IPv4 reject helpers. Runtime tests should verify nftables ICMP reject and TCP reset rules, that original packets receive `NF_DROP`, and that lower-level reject suppression cases do not crash or leak skb state.
