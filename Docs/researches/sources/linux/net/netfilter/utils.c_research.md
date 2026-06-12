# Research: sources/linux/net/netfilter/utils.c

## Purpose
`utils.c` contains shared netfilter utility functions for transport checksum verification, family-generic checksum dispatch, family-generic routing, and IPv6 hop-by-hop header length validation.

## Important APIs/Data Structures
Exported functions include `nf_ip_checksum()`, `nf_ip6_checksum()`, `nf_checksum()`, `nf_checksum_partial()`, `nf_route()`, and `nf_ip6_check_hbh_len()`. It operates on `struct sk_buff`, IPv4/IPv6 headers, `struct flowi`, and `struct dst_entry`.

## Control Flow
Checksum helpers inspect `skb->ip_summed`. For `CHECKSUM_COMPLETE` at ingress hooks they can mark checksums unnecessary if the pseudo-header validation succeeds; otherwise they fall through to `CHECKSUM_NONE` behavior and call `__skb_checksum_complete()` or the partial-head variant. `nf_checksum()` and `nf_checksum_partial()` dispatch by address family. `nf_route()` dispatches to IPv4 or IPv6 routing helpers. `nf_ip6_check_hbh_len()` pulls enough bytes for the hop-by-hop header, walks TLVs, validates option lengths, and handles jumbo payload constraints.

## Dependencies
The file depends on core netfilter headers, IPv4/IPv6 checksum helpers, skb checksum APIs, and IPv4/IPv6 route helpers. `nf_ip_checksum()` is inside `CONFIG_INET`.

## Integration Points
These exports are used by netfilter expressions and targets that need checksum validation or route lookup without duplicating family-specific code. `nf_ip6_check_hbh_len()` is a validation helper for IPv6 extension-header consumers.

## Risks
Checksum pseudo-header calculations are sensitive to argument order, hook context, and partial length handling. IPv6 jumbo option validation must reject malformed lengths and avoid pulling beyond skb data. Incorrect return values can turn malformed packets into accepted packets or cause valid packets to be dropped.

## Test/Build Signals
Build under IPv4/IPv6 combinations. Exercise TCP/UDP and non-TCP/UDP checksums for `CHECKSUM_COMPLETE`, `CHECKSUM_NONE`, and partial checks. Test IPv6 hop-by-hop headers with pad options, valid jumbo payloads, malformed lengths, and short skbs.
