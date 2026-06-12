# Research: sources/linux/net/ipv4/ah4.c

## Purpose
This file implements the IPv4 IPsec Authentication Header (AH) transform for XFRM. It authenticates outbound packets by inserting AH and computing an integrity check value, verifies inbound AH packets, handles PMTU/redirect ICMP errors, and registers the AH XFRM type and IPv4 protocol handler.

## Important APIs and Data Structures
- `struct ah_skb_cb` stores XFRM skb control data plus temporary crypto workspace.
- `ah_alloc_tmp()` lays out temporary storage for copied IP header/options, ESN high sequence bits, ICV buffers, `ahash_request`, and scatterlists.
- `ip_clear_mutable_options()` zeroes mutable IPv4 options and extracts final destination from source-route options for ICV calculation.
- `ah_output()` and `ah_input()` are the XFRM transform output/input callbacks.
- `ah_output_done()` and `ah_input_done()` complete asynchronous crypto digest operations.
- `ah_init_state()` allocates and validates `struct ah_data` for an XFRM state.
- `ah_type` registers the XFRM AH type; `ah4_protocol` registers IPv4 protocol handling for `IPPROTO_AH`.

## Control Flow
Outbound processing prepares writable skb data, points at the AH header, allocates temporary crypto storage, saves mutable IPv4 header fields/options, clears the transmitted mutable fields, fills AH header fields, builds scatterlists over the skb and optional ESN high sequence value, and computes the digest. Synchronous success copies the truncated ICV into AH and restores saved IPv4 fields/options; asynchronous completion does the same in `ah_output_done()` before resuming XFRM output.

Inbound processing validates that the AH header is pullable and has an expected aligned length, unclones the skb, allocates temporary storage, saves the original IP header and received auth data, zeroes mutable fields and AH auth bytes, pushes the IP header into the authenticated byte stream, computes the digest, compares with `crypto_memneq()`, removes AH from the packet, restores the original IP header, and returns the next-header protocol. `ah4_err()` maps relevant ICMP errors to XFRM state lookup and PMTU/redirect updates.

## Dependencies
The file depends on XFRM core, IPv4 headers/options, Linux crypto ahash API, scatterlist helpers, skb data manipulation, ICMP error handling, and algorithm descriptions from XFRM auth algorithm metadata.

## Integration Points
`ah4_init()` registers `ah_type` for `AF_INET` and `ah4_protocol` for `IPPROTO_AH`; module exit deregisters both. The Makefile builds this file when `CONFIG_INET_AH` is enabled. XFRM policy/state management supplies `struct xfrm_state` objects with authentication algorithms and AH properties.

## Risks
AH correctness is fragile around mutable IPv4 option handling, source routing final-destination substitution, ESN high sequence inclusion, and asynchronous crypto lifetime. Header-length alignment differs for `XFRM_STATE_ALIGN4` versus default 8-byte alignment. Any failure to restore IP header fields after digest calculation can corrupt packets. The inspected source includes duplicated lines such as a repeated `ah->hdrlen` assignment and repeated `break`, which are useful build/style review signals.

## Test and Build Signals
Build signals include `CONFIG_INET_AH`, `CONFIG_XFRM_AH`, crypto ahash availability, and successful module init registration. Runtime tests should exercise AH transport and tunnel mode, ESN and non-ESN states, multiple auth algorithms/truncation lengths, IPv4 packets with mutable options, PMTU ICMP handling, bad ICV rejection, and asynchronous crypto completion.
