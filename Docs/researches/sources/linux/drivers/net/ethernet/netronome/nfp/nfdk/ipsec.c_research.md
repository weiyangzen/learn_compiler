# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfdk/ipsec.c

## Purpose
This file adds the NFDK TX-side IPsec checksum flag adjustment used when IPsec offload is enabled. It is intentionally small and only exists for `CONFIG_NFP_NET_IPSEC` builds.

## Important APIs and Data Structures
- `nfp_nfdk_ipsec_tx(u64 flags, struct sk_buff *skb)` receives the already-built NFDK metadata flags and returns updated descriptor flags.
- It reads the current `xfrm_state` with `xfrm_input_state(skb)` and the packet IP header with `ip_hdr(skb)`.
- It sets `NFDK_DESC_TX_L3_CSUM` and `NFDK_DESC_TX_L4_CSUM` from `nfdk.h`.

## Control Flow
The function checks whether the xfrm offload state has a device and whether that device advertises `NETIF_F_HW_ESP_TX_CSUM`. If so, IPv4 traffic gets the L3 checksum flag and all eligible ESP checksum offloads get the L4 checksum flag. The modified flag word is returned to the NFDK TX path.

## Dependencies
It depends on Linux XFRM/IPsec state, netdev feature flags, `nfp_net.h`, and `nfdk.h`. The declaration is conditionally exported by `nfdk.h`; without IPsec support the header supplies a no-op inline replacement.

## Integration Points
`dp.c` calls this helper after metadata preparation when `ipsec` metadata was attached by `nfp_net_ipsec_tx_prep()`. It directly affects the metadata descriptor written to firmware.

## Risks
The helper assumes `xfrm_input_state(skb)` and `ip_hdr(skb)` are valid for packets reaching this IPsec branch. Incorrect feature negotiation could set checksum flags firmware does not support, while missing flags would reduce offload correctness/performance.

## Test and Build Signals
Build coverage requires `CONFIG_NFP_NET_IPSEC=y/m`. Runtime validation should include IPv4 and IPv6 ESP TX offload with `NETIF_F_HW_ESP_TX_CSUM`, checking that hardware checksum offload works and no fallback/drop counters unexpectedly rise.
