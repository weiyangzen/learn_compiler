# Research: sources/linux/tools/testing/selftests/bpf/progs/xdpwall.c

## Purpose
This XDP program is a firewall-style parser used by selftests. It filters IPv6 traffic, optionally parses GUE-encapsulated inner IPv4/IPv6 packets, consults address and port maps, and decides pass/drop.

## Important APIs/Data Structures
Maps include IPv6 and IPv4 address hash maps, an IPv4 LPM trie, TCP and UDP port arrays. Data structures include `v4_lpm_key`, `v4_lpm_val`, `fw_match_info`, and `pkt_info`. Packet flags track tunnel, TCP SYN, ACK, RST, and QUIC initial markers.

## Control Flow
The entry program parses Ethernet and accepts only outer IPv6. `parse_ipv6_gue` initializes packet metadata and, for UDP destination 6666, switches to inner IPv4 or IPv6 headers. It passes ICMPv6, drops non-TCP/UDP, runs source/destination IP filters, bounds-checks the transport header, parses TCP/UDP ports, records map matches, passes non-SYN TCP traffic, and drops remaining traffic.

## Dependencies
It depends on kernel networking headers, BPF maps including LPM trie with `BPF_F_NO_PREALLOC`, endian helpers, and safe XDP packet pointer arithmetic.

## Integration Points
Userspace tests populate the filtering maps and inject plain or GUE-encapsulated packets. The XDP action is the primary observable output.

## Risks
The current policy computes match information but ultimately drops most non-ICMPv6 and SYN traffic, so map contents may be used more for parser/verifier coverage than allowlisting. GUE parsing is narrow and assumes fixed headers.

## Test/Build Signals
Expected signal is successful BPF load, pass for ICMPv6 and non-SYN TCP after parsing, and drops for malformed, unsupported, or policy-rejected packets.
