# Research: sources/linux/net/ipv4/esp4.c

## Purpose

`esp4.c` implements the IPv4 ESP XFRM transform. It registers ESP as an IPv4 XFRM type and protocol handler, initializes ESP crypto state, encrypts outbound packets, decrypts inbound packets, handles ESP-in-UDP and optional ESP-in-TCP encapsulation, processes PMTU/redirect ICMP errors, and exports common ESP output/input helpers used by offload code.

## Important APIs/Data Structures

- `struct esp_skb_cb` overlays `skb->cb` with XFRM callback state plus a temporary crypto allocation pointer.
- `struct esp_output_extra` stores ESN sequence-high handling data and the displaced ESP header offset.
- `esp_alloc_tmp()`, `esp_tmp_extra()`, `esp_tmp_iv()`, `esp_tmp_req()`, and `esp_req_sg()` allocate and lay out AEAD request scratch space, IV, and scatterlists.
- `esp_output_head()` prepares outbound payload/trailer storage, fills padding/trailer bytes, handles encapsulation header placement, and decides whether encryption can be in-place.
- `esp_output_tail()` builds AEAD scatterlists, handles ESN header adjustment, sets associated data, derives the IV from the sequence number, and invokes `crypto_aead_encrypt()`.
- `esp_input()` prepares inbound scatterlists and invokes `crypto_aead_decrypt()`.
- `esp_input_done2()` removes ESP trailer/authentication data, handles NAT-T source updates, fixes checksum state, adjusts transport headers, and returns the inner protocol.
- `esp_init_state()`, `esp_init_aead()`, and `esp_init_authenc()` create `crypto_aead` state and compute XFRM header/trailer lengths.
- `esp_type` and `esp4_protocol` are the registered XFRM type/protocol descriptors.

## Control Flow

Module initialization registers `esp_type` for `AF_INET` and then registers the IPv4 protocol handler for `IPPROTO_ESP`. Outbound XFRM calls `esp_output()`: it records the original protocol, computes padding and authenticated length, prepares the skb through `esp_output_head()`, writes SPI/sequence fields, pushes the skb to the outer network header, and calls `esp_output_tail()` for encryption. Completion runs through `esp_output_done()` or `esp_output_done_esn()`, then resumes normal XFRM output or queues ESP-in-TCP data.

Inbound packets enter through the XFRM receive path and call `esp_input()`. The function validates the ESP header and IV, performs copy-on-write when needed, allocates request state, adjusts ESN associated data if configured, and decrypts. Synchronous completion immediately calls `esp_input_done2()`; asynchronous completion resumes through `esp_input_done()` or `esp_input_done_esn()`. The final step trims authentication/padding bytes, handles encapsulation side effects, and returns the decrypted next-header value to XFRM.

## Dependencies

The file depends on the kernel crypto AEAD API, XFRM state and protocol registration, skb scatter/gather helpers, IPv4 routing/error helpers, UDP/TCP encapsulation headers, NAT-T key-manager notification (`km_new_mapping()`), ARP/ICMP PMTU integration through IPv4 helpers, and optional `CONFIG_INET_ESPINTCP`.

## Integration Points

`esp4_offload.c` reuses exported helpers `esp_output_head()`, `esp_output_tail()`, and `esp_input_done2()` for software fallback and hardware offload finalization. XFRM core calls the `esp_type` methods for state initialization, destruction, input, and output. IPv4 protocol registration routes ESP packets and ICMP errors to `xfrm4_rcv`, `xfrm_input`, and `esp4_err()`. Encapsulation paths integrate with UDP NAT-T and optional TCP ULP ESP support.

## Risks

The most sensitive areas are skb memory layout, scatterlist length calculations, and ESN header movement. Incorrect associated-data length, IV placement, or trailer trimming can break authentication or corrupt packet headers. Asynchronous crypto completion must free `ESP_SKB_CB(skb)->tmp` exactly once and resume the correct XFRM path. Encapsulation handling has MTU limits and source-port remapping behavior that must remain consistent with key management and NAT traversal. Any changes around skb linearization/frags must preserve page reference accounting in `esp_ssg_unref()`.

## Test/Build Signals

Build signals include successful compilation with and without `CONFIG_INET_ESPINTCP`, AEAD/authenc support, and module alias registration. Runtime signals include IPv4 IPsec tunnel and transport mode traffic, AEAD and authenc SAs, ESN SAs, UDP NAT-T, optional TCP encapsulation, PMTU/redirect ICMP processing, and asynchronous crypto drivers. Packet tests should check outbound encryption, inbound decryption, replay/ESN compatibility, trailer padding validation, checksum state after NAT-T transport mode, and error paths for oversized encapsulated packets.
