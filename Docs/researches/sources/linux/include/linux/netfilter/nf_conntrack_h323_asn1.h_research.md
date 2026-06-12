# Research: sources/linux/include/linux/netfilter/nf_conntrack_h323_asn1.h

## Purpose
`nf_conntrack_h323_asn1.h` declares the specialized BER/PER decoding interface used by the H.323 conntrack/NAT helper. It is intentionally narrow: it decodes only the H.225, H.245, and RAS fields needed for netfilter expectation and NAT processing.

## Important APIs/Data Structures
- `Q931` wraps a Q.931 message type enum and decoded `H323_UserInformation`.
- Decode return codes are `H323_ERROR_NONE`, `H323_ERROR_STOP`, `H323_ERROR_BOUND`, and `H323_ERROR_RANGE`.
- `DecodeRasMessage()` decodes RAS payloads into `RasMessage`.
- `DecodeQ931()` decodes Q.931 signaling into `Q931`.
- `DecodeMultimediaSystemControlMessage()` decodes H.245 control payloads into `MultimediaSystemControlMessage`.

## Control Flow
H.323 helper code passes packet payload bytes and length to one of the decoder functions. On success, the returned typed structure exposes message choices, option bitmasks, transport addresses, fast-start channels, and control messages that conntrack can inspect. Stop and error return codes let the parser distinguish an intentional early stop from bounds or range failures.

## Dependencies
The header depends on kernel types and the generated H.323 data model in `nf_conntrack_h323_types.h`. It does not allocate memory itself and relies on callers to supply destination objects.

## Integration Points
This file is the boundary between raw H.323 ASN.1 packet bytes and the H.323 conntrack/NAT logic declared in `nf_conntrack_h323.h`. The decoded structures are used to find embedded call-signaling, RAS, H.245, RTP, RTCP, T.120, and forwarding addresses.

## Risks
The decoder is deliberately incomplete and optimized for NAT needs, not a full ASN.1 implementation. Comments state limitations such as a maximum of 30 fast-start entries and IPv4-only decoding in the original design. Bounds and range errors must be treated conservatively because malformed network input reaches these functions.

## Test/Build Signals
Build the H.323 helper and run decoder tests with representative RAS, Q.931, and H.245 messages. Negative tests should include truncated payloads, excessive fast-start entries, unexpected choices, and values outside supported ranges.
