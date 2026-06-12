# Research: sources/linux/include/net/ah.h

## Purpose

This header provides the small shared Authentication Header (AH) support contract for IPsec code. It defines per-state cryptographic metadata and a helper for locating an AH header inside an skb.

## Important APIs/Data Structures

`struct ah_data` stores the full integrity check value length, truncated integrity check value length, and the `struct crypto_ahash *` transform used for AH authentication. `ip_auth_hdr()` casts the skb transport header to `struct ip_auth_hdr *`, giving AH users a common way to access the protocol header after transport header positioning.

## Control Flow

The header itself does not implement AH processing. Consumers prepare or receive an skb, ensure the transport header points at the AH header, call `ip_auth_hdr()`, and use `ah_data` fields to size and verify or generate the integrity value through the configured async hash transform.

## Dependencies

It depends on `linux/skbuff.h` for `struct sk_buff` and `skb_transport_header`. `struct crypto_ahash` and `struct ip_auth_hdr` are forward declared so consumers can include the concrete crypto or protocol headers only where needed.

## Integration Points

The declarations are used by IPv4/IPv6 AH and xfrm/IPsec implementations. `ah_data` is the state attached to security associations, while `ip_auth_hdr()` integrates with skb parsing after the network stack has selected AH as the transport protocol.

## Risks

`ip_auth_hdr()` is a raw cast and assumes skb header offsets are valid and already pulled far enough. Incorrect `icv_full_len` or `icv_trunc_len` values can break authentication sizing. The crypto transform lifetime is not managed here, so users must handle allocation and cleanup elsewhere.

## Test/Build Signals

Build signals come from IPsec/AH configurations using this header with crypto hash support. Runtime signals include AH packet authentication, truncated ICV handling, malformed skb rejection, and xfrm state teardown without transform leaks.
