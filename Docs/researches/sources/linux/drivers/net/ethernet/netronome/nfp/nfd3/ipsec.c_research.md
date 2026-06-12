# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfd3/ipsec.c

## Purpose
This file adds the NFD3 transmit descriptor checksum setup needed for IPsec ESP hardware offload. It is compiled when NFP net IPsec support is enabled and otherwise replaced by an empty inline stub from `nfd3.h`.

## Important APIs/Data Structures
- The only exported function is `nfp_nfd3_ipsec_tx(struct nfp_nfd3_tx_desc *txd, struct sk_buff *skb)`.
- It reads `struct xfrm_state`, `struct xfrm_offload`, and the outer `struct iphdr`.
- It writes NFD3 TX descriptor flags: `NFD3_DESC_TX_CSUM`, `NFD3_DESC_TX_IP4_CSUM`, `NFD3_DESC_TX_UDP_CSUM`, and `NFD3_DESC_TX_TCP_CSUM`.

## Control Flow
- The function first checks whether the XFRM offload device exists and advertises `NETIF_F_HW_ESP_TX_CSUM`.
- It enables checksum offload and IPv4 checksum flag for IPv4 outer packets.
- It selects the L4 protocol from `xo->proto` for transport mode or `xo->inner_ipproto` for tunnel mode.
- It sets UDP or TCP checksum flags for supported protocols and otherwise leaves after the generic checksum flag setup.

## Dependencies
- Includes `<net/xfrm.h>`, `../nfp_net.h`, and `nfd3.h`.
- Depends on the SKB carrying XFRM/IPsec offload state already prepared by the higher TX path in `dp.c`.
- Uses Linux IP protocol constants and XFRM mode constants.

## Integration Points
- `nfp_nfd3_tx()` calls this after metadata and TSO setup when IPsec metadata preparation reported an IPsec packet.
- The descriptor flags produced here are consumed by NFD3 firmware/hardware TX processing.
- The compile-time integration is controlled by `CONFIG_NFP_NET_IPSEC`.

## Risks
- Unsupported XFRM modes silently return after setting only generic checksum flags, so callers must ensure only transport/tunnel modes reach this path when checksum completion is expected.
- The code assumes `xfrm_input_state(skb)`, `xfrm_offload(skb)`, and `ip_hdr(skb)` are valid for IPsec TX packets.
- It only marks TCP and UDP L4 checksum offload; other inner protocols do not get a protocol-specific descriptor flag.

## Test/Build Signals
- Build signals require compiling with and without `CONFIG_NFP_NET_IPSEC` to cover the real function and stub declaration.
- Runtime signals include ESP TX offload in transport and tunnel mode with TCP and UDP payloads, checking that hardware checksum flags are set and packets are accepted by peers.
- Failure signals are checksum errors or missing offload behavior when `NETIF_F_HW_ESP_TX_CSUM` is advertised.
