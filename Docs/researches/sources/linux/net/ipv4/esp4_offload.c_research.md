# Research: sources/linux/net/ipv4/esp4_offload.c

## Purpose

`esp4_offload.c` adds IPv4 ESP GSO/GRO and XFRM hardware/software offload support. It registers a net offload handler for `IPPROTO_ESP` and an XFRM type-offload descriptor that can receive GRO packets, segment outbound ESP GSO packets, prepare ESP encapsulation, complete inbound offload, and transmit through hardware offload or software fallback.

## Important APIs/Data Structures

- `esp4_gro_receive()` parses SPI/sequence, finds or reuses the inbound XFRM state, marks the skb for GRO, sets ESP/XFRM skb control fields, and hands the skb to `xfrm_input()`.
- `esp4_gso_encap()` writes the ESP SPI/sequence header for GSO and records the original protocol in `xfrm_offload`.
- `xfrm4_tunnel_gso_segment()`, `xfrm4_transport_gso_segment()`, `xfrm4_beet_gso_segment()`, and `xfrm4_outer_mode_gso_segment()` segment based on XFRM outer mode.
- `esp4_gso_segment()` validates ESP GSO state, removes ESP header/IV from the skb view, adjusts offload features, and delegates to the appropriate mode-specific segmentation path.
- `esp_input_tail()` completes inbound offload by validating header availability, fixing checksum state when crypto was not completed, and calling `esp_input_done2()`.
- `esp_xmit()` builds outbound ESP packets for hardware offload or software fallback, manages sequence advancement, updates IPv4 total length/checksum, and attaches secpath extension state for hardware.
- `esp4_offload` and `esp_type_offload` are the registered net and XFRM offload descriptors.

## Control Flow

Initialization registers ESP XFRM type offload for `AF_INET`, then adds the `IPPROTO_ESP` inet offload callbacks. GRO receive first pulls to the current GRO offset, parses ESP identifiers, attaches or looks up the inbound XFRM state, marks `XFRM_GRO`, records SPI metadata, and returns `-EINPROGRESS` after invoking `xfrm_input()`.

Outbound GSO enters `esp4_gso_segment()`. It checks `SKB_GSO_ESP`, validates the state SPI, pulls past ESP header/IV, disables unsupported checksum/scatter-gather features when hardware ESP is unavailable, marks `XFRM_GSO_SEGMENT`, and segments according to tunnel, transport, or BEET mode. XFRM transmit offload calls `esp_xmit()`, which computes ESP padding/trailer lengths, optionally uses `esp_output_head()` for fallback or UDP-encap hardware cases, writes SPI/sequence, updates IPv4 header fields, and either marks the skb for hardware `XFRM_XMIT` or calls `esp_output_tail()` for software crypto.

## Dependencies

The file depends on XFRM offload structures, ESP helpers exported by `esp4.c`, Linux GRO/GSO APIs, IPv4 header helpers, crypto AEAD metadata, netdev feature flags such as `NETIF_F_HW_ESP`, and UDP encapsulation constants. It also depends on inet offload registration and XFRM type-offload registration.

## Integration Points

`esp4.c` provides `esp_output_head()`, `esp_output_tail()`, and `esp_input_done2()`. XFRM core calls `esp_type_offload` methods during offloaded input and transmit. The network stack calls `esp4_offload` GRO/GSO callbacks for ESP packets. Net devices advertise ESP hardware capabilities through feature flags consumed by `esp4_gso_segment()` and `esp_xmit()`.

## Risks

Offload paths are sensitive to skb header offsets and feature negotiation. A wrong pull/push, transport-header adjustment, or feature mask can produce invalid segments or send packets to hardware with unsupported checksum requirements. Sequence handling must advance correctly for segmented and non-segmented packets and carry into the high ESN word on wrap. UDP encapsulation has special handling because skb mac header semantics differ from the normal XFRM stack. GRO state lookup must reset secpath and flush GRO on failures to avoid leaking partially attached XFRM state.

## Test/Build Signals

Build signals include module compilation with XFRM offload and ESP enabled. Runtime signals include ESP GRO aggregation, ESP GSO segmentation for tunnel/transport/BEET, hardware ESP transmit, software fallback when hardware features are absent, UDP-encapsulated ESP offload, and inbound completion with both `CRYPTO_DONE` and non-`CRYPTO_DONE` flags. Device-feature matrix testing should cover `NETIF_F_HW_ESP`, `NETIF_F_HW_ESP_TX_CSUM`, GSO partial features, and mismatched offload device selection.
