# Research: sources/linux/include/net/esp.h

## Purpose
`esp.h` declares shared IPsec ESP helpers and state used by IPv4 and IPv6 ESP input/output implementations.

## Important APIs/data structures
Important definitions are `ip_esp_hdr`, `esp_output_fill_trailer`, `struct esp_info`, and declarations for IPv4/IPv6 output head/tail and input completion helpers: `esp_output_head`, `esp_output_tail`, `esp_input_done2`, `esp6_output_head`, `esp6_output_tail`, and `esp6_input_done2`.

## Control flow
ESP output code prepares `esp_info`, fills padding/trailer bytes with optional traffic-flow-confidentiality padding, encrypts/authenticates through head/tail helpers, and completes protocol-specific output. Input completion helpers finish decapsulation after crypto.

## Dependencies
It depends on sk_buffs, ESP header definitions, and XFRM state.

## Integration points
It integrates XFRM/IPsec ESP processing with IPv4 and IPv6 network stacks and crypto completion paths.

## Risks
Trailer padding length/protocol byte placement must match ESP format. `ip_esp_hdr` assumes the skb transport header points at ESP. `esp_info` length fields must stay consistent across head/tail crypto processing.

## Test/build signals
Build signals include XFRM ESP IPv4/IPv6 support. Runtime tests should cover ESP transport/tunnel mode, padding, TFC padding, fragmentation/scatterlist behavior, and crypto completion error paths.
