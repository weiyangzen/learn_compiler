# Research: sources/linux/net/ipv4/icmp.c

## Purpose
`icmp.c` implements the IPv4 ICMP protocol layer. It builds and sends ICMP replies/errors, rate-limits outgoing messages, receives and dispatches ICMP messages, delivers ICMP errors to transport/raw/ping sockets, implements extended echo probe support, supports RFC 4884/5837 error extensions, and initializes per-CPU ICMP control sockets.

## Important APIs and Data Structures
- `struct icmp_bxm` is the local send descriptor containing source skb, copied header/data, checksum state, head/data lengths, and echoed IP options.
- `const struct icmp_err icmp_err_convert[]` maps destination-unreachable codes to errno/fatal pairs and is exported.
- `struct icmp_control` maps ICMP type to handler and error-class flag.
- `static DEFINE_PER_CPU(struct sock *, ipv4_icmp_sk)` stores per-CPU raw ICMP sockets used for transmit.
- Exported APIs include `__icmp_send()`, `icmp_ndo_send()` under NAT, `icmp_build_probe()`, `ip_icmp_error_rfc4884()`, `icmp_err()`, `icmp_rcv()`, `icmp_global_allow()`, `icmp_global_consume()`, and `icmp_out_count()`.

## Control Flow
Transmit begins in either `__icmp_send()` for errors or `icmp_reply()` for echo/timestamp replies. The code validates that replies are allowed by RFC rules: no physical broadcast/multicast replies, no IP broadcast/multicast error replies, only first fragments, and no ICMP-error-to-ICMP-error loops. It applies global token-bucket rate limiting and optional peer route rate limiting, locks the current CPU's ICMP socket, computes source/destination and route including XFRM handling, copies as much of the original datagram as fits, optionally appends ICMP extensions, computes checksum through `icmp_push_reply()`, and pushes the packet with IP output.

Receive enters `icmp_rcv()`. It performs XFRM policy checks, increments ICMP stats, validates checksum, pulls the ICMP header, handles extended echo specially, applies broadcast/multicast filtering rules, sends echo replies to ping sockets, drops unknown types, and dispatches known types through `icmp_pointers`. Error handlers such as `icmp_unreach()` validate the quoted IP header, handle PMTU policy, update stats, warn on bogus broadcast errors when configured, and deliver errors through `icmp_socket_deliver()`.

Extended echo handling in `icmp_build_probe()` validates RFC 8335 query structure, resolves an interface by name/index/address, and encodes status bits for active, IPv4, and IPv6 availability. RFC 4884/5837 extension support clones and pads the original skb, adds an extension header and interface-identification object, computes extension checksum, and updates the ICMP header length field.

Initialization creates a raw ICMP control socket per possible CPU, enlarges the send buffer, disables PMTU discovery for those sockets, and registers per-netns ICMP sysctl defaults via `icmp_sk_ops`.

## Dependencies
- IP route, XFRM, L3 master, FIB, DSCP, and security flow classification helpers.
- Raw, ping, TCP, UDP, and `inet_protos` error-handler dispatch.
- Netfilter/NAT integration when `CONFIG_NF_NAT` is enabled.
- Per-netns IPv4 sysctls for rate limits, echo behavior, extension masks, and PMTU policy.
- SNMP/stat macros for ICMP counters and tracepoints from `trace/events/icmp.h`.

## Integration Points
- Protocol registration elsewhere points `IPPROTO_ICMP` receive/error paths at `icmp_rcv()` and `icmp_err()`.
- Transport protocols receive ICMP errors through their `inet_protos[protocol].err_handler`.
- Ping sockets receive echo replies and errors through `ping_rcv()` and `ping_err()`.
- NAT device operations can call `icmp_ndo_send()` to rewrite the quoted source before sending an error.
- XFRM policies affect both incoming ICMP validation and outgoing ICMP route lookup.
- Sysctl initialization in `icmp_sk_init()` supplies namespace defaults used throughout send/receive logic.

## Risks
- Rate limiting uses intentionally racy global credits for performance; changes must preserve acceptable over-consumption behavior.
- ICMP error generation touches many packet header offsets, including quoted packets and optional IP options. Incorrect offset handling can cause malformed errors or memory access bugs.
- XFRM route relookup in `icmp_route_lookup()` temporarily manipulates skb destination state and transport headers; it is high risk for reference-count and route-type regressions.
- Extended echo interface lookup paths mix RCU and reference-counted device access. Missing `dev_put()` or invalid pointer lifetime could leak or race.
- PMTU handling depends on `sysctl_ip_no_pmtu_disc`, strict tag validation, and protocol err_handlers. Small behavior changes can break path MTU discovery.

## Test and Build Signals
- Build should include variants with and without `CONFIG_NF_NAT` and `CONFIG_IPV6`.
- Runtime tests should cover echo, timestamp, destination unreachable, fragmentation-needed PMTU, redirects, parameter problem, time exceeded, unknown types, and broadcast/multicast suppression.
- Rate-limit tests should exercise global `icmp_msgs_per_sec`/burst and per-peer `icmp_ratelimit`.
- Extension tests should validate RFC 4884 extension length/checksum and RFC 8335 extended echo status responses.
- Error-delivery tests should verify raw socket, ping socket, TCP/UDP protocol handler, NAT rewrite, and XFRM-protected paths.
