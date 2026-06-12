# Research: sources/linux/drivers/net/ovpn/io.h

## Purpose
This header declares the OpenVPN data-path API and constants shared between the netdevice, transport, and crypto layers.

## Important APIs/Data Structures
`OVPN_HEAD_ROOM` defines required headroom for OpenVPN DATA_V2 plus UDP/TCP and IP headers. `OVPN_MAX_PADDING` defines encryption padding allowance. `OVPN_KEEPALIVE_SIZE` and `ovpn_keepalive_message` define the special keepalive payload. Function declarations cover netdev TX, receive, special transmit, and encrypt/decrypt completion callbacks.

## Control Flow
The header has no runtime flow. The normal flow is netdevice TX through `ovpn_net_xmit`, transport RX through `ovpn_recv`, optional keepalive/special messages through `ovpn_xmit_special`, and async crypto completions through the post callbacks.

## Dependencies
It depends on OpenVPN protocol constants and kernel networking types supplied by including translation units. The declared functions use `struct sk_buff`, `struct net_device`, and `struct ovpn_peer`.

## Integration Points
`main.c`, `crypto_aead.c`, UDP/TCP transport code, peer keepalive code, and socket receive paths include this header to call into the IO layer.

## Risks
`OVPN_HEAD_ROOM` must remain consistent with the AEAD encapsulation format and transport header requirements. Underestimating headroom causes costly reallocations or TX failures; overestimating reduces effective MTU.

## Test/Build Signals
Build should catch prototype mismatches across IO users. Runtime tests should confirm device MTU/headroom from `main.c` accommodates encrypted UDP and TCP packets without unexpected head expansion failures.
