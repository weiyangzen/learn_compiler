# Research: sources/linux/include/linux/netfilter/nf_conntrack_h323.h

## Purpose
`nf_conntrack_h323.h` defines the H.323 conntrack helper's shared master state, address extraction API, protocol ports, RTP channel limits, and the optional NAT hook table used to rewrite H.225/H.245/RAS signaling.

## Important APIs/Data Structures
- `RAS_PORT` and `Q931_PORT` define the default H.323 RAS and Q.931 signaling ports, 1719 and 1720.
- `H323_RTP_CHANNEL_MAX` limits tracked RTP channel slots to four.
- `struct nf_ct_h323_master` stores original/NATed signaling ports, RTP ports per channel and direction, and a union for RAS timeout or split TPKT length tracking.
- `get_h225_addr()` extracts an address and port from a decoded H.225 `TransportAddress`.
- `struct nfct_h323_nat_hooks` is a table of NAT callbacks for H.245, H.225, signaling, RAS, RTP/RTCP, T.120, call forwarding, and Q.931 rewrites.
- `nfct_h323_nat_hook` is the RCU-published optional NAT hook table.

## Control Flow
The H.323 conntrack helper decodes Q.931, H.225, H.245, or RAS payloads into the ASN.1-derived structures, extracts embedded transport addresses, creates expectations for related signaling/media connections, and stores per-master state in `nf_ct_h323_master`. If NAT is active, the helper calls the relevant function pointer from `nfct_h323_nat_hooks` to rewrite embedded addresses and ports while updating expectations.

## Dependencies
The header depends on netfilter core, skbuff, kernel types, H.323 ASN.1 type definitions, conntrack expectations, and tuple direction constants. It uses `union nf_inet_addr` and `enum ip_conntrack_info` from netfilter/conntrack interfaces.

## Integration Points
It connects H.323 conntrack parsing code, H.323 NAT code, ASN.1 decoders declared in `nf_conntrack_h323_asn1.h`, and expectation management. The NAT hook table allows an optional NAT module to handle protocol-specific payload changes without hard-linking it into conntrack.

## Risks
H.323 signaling embeds addresses deeply in ASN.1 structures, so wrong choice tags or offsets can rewrite unrelated data. TPKT splitting state is per direction and must remain synchronized with stream parsing. NAT hook calls pass `unsigned char **data`, which may change if skb data is expanded or reallocated. RCU pointer use and expectation lifetime are critical.

## Test/Build Signals
Build H.323 conntrack and NAT modules together and separately. Runtime tests should cover RAS registration/admission, Q.931 setup/connect/facility, H.245 logical channel open/ack, RTP/RTCP expectation creation, NAT rewrite paths, split TPKT packets, and module unload/reload.
