# Research: sources/linux/include/net/netfilter/nf_reject.h

## Purpose
Provides a checksum-screening helper used by reject paths to decide whether an incoming packet protocol is suitable for generating reject responses based on full-payload checksum coverage.

## Important APIs/Data Structures
`nf_reject_verify_csum()` inspects the transport protocol and, for UDP, reads the UDP header to reject zero-checksum packets; it returns false for GRE, AH, ESP, SCTP, and UDPLITE because they either have other integrity checks or partial/optional checksum semantics.

## Control Flow
Reject code calls the inline helper with the skb, transport data offset, and IP protocol. The helper may pull a small UDP header through `skb_header_pointer()` and returns whether reject processing should trust checksum semantics enough to continue.

## Dependencies
Depends on protocol numbers from UAPI IP headers, sk_buffs, UDP header layout, and `skb_header_pointer()` availability via included networking headers.

## Integration Points
Used by IPv4/IPv6 reject implementations and nftables reject expressions before sending ICMP/TCP reset style responses.

## Risks
Generating reject messages for packets without reliable end-to-end checksum coverage can amplify spoofed or corrupted traffic. UDP zero-checksum handling depends on a readable UDP header; unreadable headers are treated as acceptable for later validation.

## Test/Build Signals
Runtime signals are protocol-specific reject behavior: UDP zero-checksum packets should not generate rejects, while ordinary TCP/UDP packets should pass this helper.
