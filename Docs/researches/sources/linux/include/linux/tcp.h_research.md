# Research: sources/linux/include/linux/tcp.h

## Purpose
Defines internal TCP protocol state, header helpers, option metadata, request/timewait socket extensions, and socket-option helper declarations.

## Important APIs/Data Structures
Key structures include `tcp_fastopen_cookie`, `tcp_sack_block_wire`, `tcp_sack_block`, `tcp_options_received`, `tcp_request_sock`, `tcp_sock`, and `tcp_timewait_sock`. Helpers read TCP headers from skbs, compute option and total header lengths, clear negotiated options, access TCP containers with `tcp_sk()`, handle saved SYN data, tune Fast Open queues, clamp MSS, and test timestamp features.

## Control Flow
Transmit and receive paths use skb header helpers before parsing options. Connection setup stores SYN, SACK, timestamp, Fast Open, AccECN, MPTCP, SMC, MD5, or AO state in request and full socket structures. Deferred flags mark work for release callbacks and timer handling.

## Dependencies
The header includes skbuff, socket, inet connection, timewait, minmax, and TCP UAPI definitions. Many fields depend on `CONFIG_BPF`, `CONFIG_MPTCP`, `CONFIG_SMC`, `CONFIG_TCP_MD5SIG`, `CONFIG_TCP_AO`, and TLS device support.

## Integration Points
Core IPv4/IPv6 TCP, congestion control, BPF sock_ops, timestamping, Fast Open, security options, timewait handling, and skb/GSO code all consume this header.

## Risks
`struct tcp_sock` layout is cacheline-sensitive and documented externally. Lockless listener paths require `READ_ONCE()`. Feature-guarded fields must not be accessed without matching guards. Header-length helpers assume skb transport offsets are already valid.

## Test/Build Signals
Build broad network feature matrices. Runtime signals include TCP option negotiation, Fast Open paths, SACK/DSACK state, GSO header sizing, timewait behavior, BPF sock_ops, and socket option setter tests.
