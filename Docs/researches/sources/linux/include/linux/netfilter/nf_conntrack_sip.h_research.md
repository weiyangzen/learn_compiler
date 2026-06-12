# Research: sources/linux/include/linux/netfilter/nf_conntrack_sip.h

## Purpose
Declares the SIP conntrack helper interface for parsing SIP/SDP signaling, maintaining master state, classifying media expectations, and allowing SIP NAT helpers to rewrite message and SDP fields.

## Important APIs/Data Structures
`nf_ct_sip_master` tracks REGISTER and INVITE CSeq values plus a forced destination port. `sip_expectation_classes` classifies signaling, audio, video, and image expectations. `sdp_media_type`, `sip_handler`, and `sip_header` describe parser tables. `nf_nat_sip_hooks` contains RCU-protected NAT callbacks for SIP message adjustment, sequence adjustment, expectation rewriting, and SDP address/port/session/media rewrites. Parser APIs include `ct_sip_parse_request()`, `ct_sip_get_header()`, `ct_sip_parse_header_uri()`, parameter parsers, and `ct_sip_get_sdp_header()`.

## Control Flow
Helper code parses SIP requests/responses, locates headers by `sip_header_types`, extracts URIs and SDP fields, creates conntrack expectations for signaled media streams, and then calls NAT hooks when payload rewriting is required. Handler callbacks are method-specific and receive mutable skb payload pointers/lengths.

## Dependencies
Depends on `sk_buff`, kernel integer types, conntrack expectations, conntrack objects, and `union nf_inet_addr` from conntrack/network headers available to consumers.

## Integration Points
Integrates with SIP conntrack, SIP NAT, RTP/RTCP expectation setup, and sequence adjustment for payload length changes. `SIP_PORT` and `SIP_TIMEOUT` provide common defaults.

## Risks
SIP and SDP are text protocols with compact headers, variable formatting, and embedded addresses/ports. Offset/length mistakes can corrupt skbs, fail NAT rewrites, or create overly broad expectations. NAT hooks are RCU pointers and must be invoked with correct lifetime rules.

## Test/Build Signals
Builds with SIP conntrack/NAT helpers. Tests should include UDP/TCP SIP, compact headers, IPv4/IPv6 URIs, SDP media sections, NAT payload growth/shrink, malformed messages, and multiple concurrent media expectations.
