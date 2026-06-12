# Research: sources/linux/net/ipv6/ah6.c

## Purpose
`ah6.c` implements the IPv6 IPsec Authentication Header (AH) transform for XFRM. It authenticates outbound IPv6 packets by normalizing mutable header fields, hashing the packet plus AH metadata, and writing the truncated ICV. On input it verifies the ICV, removes AH from the packet view, and returns the authenticated next-header protocol to the XFRM receive path.

## Important APIs/data structures
The central registration objects are `ah6_type` (`struct xfrm_type`) and `ah6_protocol` (`struct xfrm6_protocol`). Runtime state is `struct ah_data` in `x->data`, containing the `crypto_ahash` transform and ICV lengths. Per-packet scratch storage is tracked through `struct ah_skb_cb`, with `struct tmp_ext` saving IPv6 addresses and extension headers while mutable fields are zeroed or rearranged.

## Control flow
Module init registers the XFRM type and IPv6 protocol handler for `IPPROTO_AH`. `ah6_output()` inserts AH metadata, saves immutable header bytes, clears mutable options and flow/hop-limit fields, builds scatterlists, and runs `crypto_ahash_digest()`. Completion copies the ICV back and restores headers before `xfrm_output_resume()`. `ah6_input()` pulls AH, validates length, clears mutable fields in a working copy, hashes the packet, compares ICVs, removes the AH header from the skb, and resumes input.

## Dependencies
This file depends on XFRM core, IPv6 protocol registration, crypto hash APIs, scatterlist/skbuff helpers, ICMPv6 PMTU/redirect handling, and optional Mobile IPv6 support for Home Address Option rearrangement.

## Integration points
It plugs into XFRM state creation via `ah6_init_state()`, into inbound protocol dispatch through `xfrm6_rcv`/`xfrm_input`, and into ICMPv6 error handling through `ah6_err()`. It exports no public symbols; the module alias binds it to IPv6 AH XFRM type loading.

## Risks
Mutable-option canonicalization is security-critical: wrong zeroing or routing/Home Address Option rearrangement can cause false authentication failure or accept altered packets. ESN handling appends high sequence bits to the authenticated data and must match replay state. Async crypto completion owns temporary buffers, so callback and synchronous paths must avoid double-free or leaks.

## Test/build signals
Build signals are the `MODULE_ALIAS_XFRM_TYPE(AF_INET6, XFRM_PROTO_AH)` alias and successful registration of both XFRM type and IPv6 protocol. Useful runtime tests are IPv6 AH transport/tunnel SAs, ESN SAs, PMTU/redirect propagation, malformed AH length rejection, and packets carrying hop/destination/routing extension headers.
