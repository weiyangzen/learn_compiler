# Research: sources/linux/include/net/netfilter/nf_dup_netdev.h

## Purpose
This header declares netdev-family duplicate and forward helpers for nftables offload/egress paths.

## Important APIs and Data Structures
APIs include `nf_dup_netdev_egress()` and `nf_fwd_netdev_egress()` for packet egress, recursion tracking through `nf_get_nf_dup_skb_recursion()`, `NF_RECURSION_LIMIT`, and `nft_fwd_dup_netdev_offload()` for flow-rule offload translation.

## Control Flow
nftables actions call duplicate or forward helpers with packet info and output interface. Recursion state limits repeated reinjection. Offload code converts dup/fwd expressions into hardware flow rules where supported.

## Dependencies
It depends on nft packet info, netdevice egress, per-skb recursion tracking, and nft flow-rule offload types.

## Integration Points
It integrates nftables netdev-family dup/fwd actions with software egress and hardware offload.

## Risks
Recursion limiting is critical to avoid loops. Offload translation must preserve software semantics, including output interface selection.

## Test and Build Signals
Build signals are nft netdev dup/fwd and offload builds. Runtime signals include duplicated/forwarded egress packets, recursion capped at the defined limit, and successful offload where drivers support it.
