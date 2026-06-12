# Research: sources/linux/net/netfilter/xt_TCPOPTSTRIP.c

## Purpose
`xt_TCPOPTSTRIP.c` implements the `TCPOPTSTRIP` target, replacing selected TCP options with NOP bytes.

## Important APIs/Data Structures
It consumes `struct xt_tcpoptstrip_target_info`, whose bitmap is queried with `tcpoptstrip_test_bit()`. TCP option traversal uses a local `optlen()` helper that protects against zero-length options.

## Control Flow
Runtime skips non-initial fragments, reads and validates the TCP header, ensures the full TCP header is writable, then walks options. Matching option kinds are overwritten with `TCPOPT_NOP`, and each changed byte pair is reflected in the TCP checksum via `inet_proto_csum_replace2()`. IPv4 uses `ip_hdrlen()`, while IPv6 finds the TCP offset with `ipv6_skip_exthdr()`.

## Dependencies
The file depends on x_tables, IPv4/IPv6 parsing, TCP headers, skb header access/writability, and checksum helpers.

## Integration Points
It registers `TCPOPTSTRIP` in the mangle table for IPv4 and optional IPv6 with protocol `IPPROTO_TCP`.

## Risks
Malformed option lengths must not loop forever or write past the header. IPv6 extension-header parsing failure drops packets. The target preserves header length by using NOP replacement rather than removing bytes.

## Test/Build Signals
Build IPv4 and IPv6 variants. Test option bitmap selection, malformed/zero-length options, fragments, IPv6 extension headers, checksum updates, and packets with no matching options.
