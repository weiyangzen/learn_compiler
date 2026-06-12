# Research: sources/linux/net/ipv6/esp6.c

## Purpose
`esp6.c` implements IPv6 IPsec Encapsulating Security Payload for XFRM. It encrypts/authenticates outbound packets, decrypts/verifies inbound packets, supports tunnel/transport/BEET/IPTFS-style postprocessing, and handles UDP or optional TCP ESP encapsulation.

## Important APIs/data structures
The main registration objects are `esp6_type` and `esp6_protocol`. Crypto state is a `struct crypto_aead *` stored in `x->data`. Per-packet state uses `struct esp_skb_cb`, `struct esp_info`, and `struct esp_output_extra` for ESN/header restoration. Public helpers `esp6_output_head()`, `esp6_output_tail()`, and `esp6_input_done2()` are exported for offload code.

## Control flow
State init selects either AEAD (`esp_init_aead()`) or authenc (`esp_init_authenc()`), sets keys/auth size, and calculates header/trailer lengths. Outbound processing determines padding/TFC, adds ESP encapsulation headers, writes SPI/sequence, builds scatterlists, derives IV from sequence number, and invokes AEAD encryption. Input validates minimum header/IV length, handles ESN header shuffling, decrypts in place, removes trailers, adjusts checksums and transport headers, handles NAT-T mapping changes, and returns the inner next header.

## Dependencies
ESP depends on XFRM core, crypto AEAD/authenc, skbuff fragment/page-frag handling, IPv6 route and ICMP PMTU updates, UDP encapsulation, optional ESP-in-TCP ULP support, and checksum helpers.

## Integration points
It registers the IPv6 ESP XFRM type and protocol, services ICMPv6 Packet Too Big/Redirect through `esp6_err()`, and exposes helpers consumed by `esp6_offload.c`. Optional TCP encapsulation queues encrypted ESP records through ESP-in-TCP sockets.

## Risks
Scatterlist construction, async crypto callbacks, page-frag ownership, and ESN header restoration are sensitive to memory lifetime bugs. Trailer parsing must reject invalid padding and dummy packets. Encapsulation postprocessing must not incorrectly accept changed NAT peer addresses or checksum states.

## Test/build signals
Build signals include `MODULE_ALIAS_XFRM_TYPE(AF_INET6, XFRM_PROTO_ESP)` and the exported ESP helpers. Tests should cover AEAD and authenc states, ESN, transport/tunnel/BEET modes, UDP encapsulation checksums, optional TCP encapsulation, malformed pad/trailer rejection, async crypto completion, and PMTU/redirect propagation.
