# Research: sources/linux/net/netfilter/nf_conntrack_sip.c

## Purpose
This module implements SIP conntrack helper support for UDP and TCP over IPv4 and IPv6. It parses SIP and SDP payloads, manages expectations for signalling and media flows, coordinates NAT rewriting hooks, refreshes SIP master timeouts, and tracks REGISTER/INVITE sequence state.

## Important APIs/Data Structures
- Exported parsers include `ct_sip_parse_request()`, `ct_sip_get_header()`, `ct_sip_parse_header_uri()`, parameter parsers, and `ct_sip_get_sdp_header()`.
- `nf_nat_sip_hooks` provides optional NAT callbacks for SIP messages, expectations, SDP addresses/ports, media, session fields, and TCP seq adjustment.
- `struct nf_ct_sip_master` stores invite/register CSeq and forced destination port.
- `sip_handlers[]` maps INVITE, UPDATE, ACK, PRACK, BYE, and REGISTER to request/response processors.
- `sip_exp_policy[]` defines signalling, audio, video, and image expectation limits/timeouts.

## Control Flow
The helper parses bounded packet buffers, not NUL-terminated strings. Header parsing supports compact header names, continuation lines, comma-separated values, and IPv4/IPv6 SIP URI forms. SDP parsing finds session and media connection addresses and media ports, then creates RTP/RTCP expectations through `set_expected_rtp_rtcp()`.

INVITE/UPDATE/ACK/PRACK messages process SDP and create media expectations. Failed final responses flush media expectations for the matching invite CSeq. BYE flushes media. REGISTER requests create inactive permanent signalling expectations; successful matching responses refresh and activate them, while failures or missing bindings flush them. UDP processes one datagram message; TCP linearizes the skb and walks messages by `Content-Length`, applying NAT sequence adjustment for total size changes.

## Dependencies
Dependencies include conntrack helper/expectation/core/zone APIs, IPv4/IPv6 parsers, routing helpers for external media decisions, UDP/TCP headers, module parameters, and optional NAT hooks.

## Integration Points
Module init registers four helpers per configured port: IPv4 UDP, IPv4 TCP, IPv6 UDP, and IPv6 TCP. NAT SIP modules use the exported parser APIs and `nf_nat_sip_hooks`. Expectations assign the SIP helper for incoming signalling where needed.

## Risks
SIP parsing is broad and security-sensitive: malformed ports, addresses, CSeq, Content-Length, or SDP can cause drops. TCP handling depends on complete SIP messages in the skb after linearization; incomplete messages are accepted without parsing. Direct/external media module parameters change expectation scope and can affect exposure. NAT hooks may mutate `dptr` and `datalen`, so size accounting must remain correct.

## Test/Build Signals
Coverage should include UDP/TCP SIP, IPv4/IPv6 URIs, compact and continued headers, multiple Contact headers, REGISTER success/failure/expiry, INVITE/UPDATE/PRACK SDP media expectations, BYE cleanup, NAT SDP rewriting and TCP seq adjustment, malformed ports below 1024, segmented TCP messages, and helper registration for custom ports.
