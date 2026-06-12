# Research: sources/linux/net/ipv6/esp6_offload.c

## Purpose
`esp6_offload.c` adds IPv6 ESP GRO/GSO and XFRM device-offload support. It lets received ESP packets enter XFRM from GRO, lets GSO packets be segmented across ESP outer modes, and prepares ESP transmit packets for hardware crypto or software fallback.

## Important APIs/data structures
The file registers `esp6_offload` (`struct net_offload`) for `IPPROTO_ESP` and `esp6_type_offload` (`struct xfrm_type_offload`) for AF_INET6 ESP. It uses `struct xfrm_offload`, `struct sec_path`, `struct xfrm_state`, `struct esp_info`, and IPv6 offload protocol tables.

## Control flow
`esp6_gro_receive()` parses SPI/sequence, finds or attaches inbound XFRM state, marks `XFRM_GRO`, records next-header offsets, and invokes `xfrm_input()`. GSO processing verifies `SKB_GSO_ESP`, removes ESP header/IV from the segmentation view, constrains feature flags for hardware support, and delegates to tunnel, transport, or BEET segmentation. Transmit offload computes ESP padding/trailer parameters, optionally prepares software ESP output, writes payload length, and either tags `XFRM_XMIT` for hardware or calls `esp6_output_tail()`.

## Dependencies
It depends on `esp6.c` exported helpers, XFRM offload state lookup and secpath management, GRO/GSO core, IPv6 offload tables, crypto AEAD sizing, and device feature flags such as `NETIF_F_HW_ESP`.

## Integration points
Module init registers both XFRM type offload and inet6 ESP offload callbacks. It cooperates with drivers advertising ESP hardware offload and with the normal ESP software path for fallback encryption/decryption.

## Risks
Offload paths are sensitive to skb header offsets and feature masking; wrong offsets can segment encrypted data incorrectly. State direction checks prevent outbound SAs from being used on inbound GRO. Sequence advancement across GSO segments must handle wrap and ESN high-bit increments correctly.

## Test/build signals
Build signals are successful `xfrm_register_type_offload()` and `inet6_add_offload()`. Runtime tests should cover GRO receive with and without `CRYPTO_DONE`, GSO ESP segmentation for tunnel/transport/BEET, hardware offload versus software fallback, sequence advancement across multi-segment skbs, and module exit deregistration.
