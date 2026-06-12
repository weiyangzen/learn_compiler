# Research: sources/linux/net/ipv6/fou6.c

## Purpose
`fou6.c` provides IPv6 tunnel encapsulation operations for Foo-over-UDP (FOU) and Generic UDP Encapsulation (GUE). It builds UDP outer headers for IPv6 tunnels and routes ICMPv6 errors from GUE-encapsulated packets back to the encapsulated protocol handler.

## Important APIs/data structures
The key operation tables are `fou_ip6tun_ops` and `gue_ip6tun_ops`, both `struct ip6_tnl_encap_ops`. Header builders use `struct ip_tunnel_encap`, `struct flowi6`, `struct sk_buff`, UDP headers, and GUE headers. Registration is through `ip6_tnl_encap_add_ops()` and deletion through `ip6_tnl_encap_del_ops()`.

## Control flow
When `CONFIG_IPV6_FOU_TUNNEL` is enabled, FOU/GUE builders call common FOU/GUE helpers to create encapsulation metadata and source port, then `fou6_build_udp()` pushes the UDP header, fills ports/length, computes IPv6 UDP checksum, and changes the outer protocol to UDP. `gue6_err()` parses the GUE header in an ICMPv6 error payload, handles direct IPv4/IPv6 encapsulation, validates flags, avoids recursive direct UDP handling, and dispatches to the encapsulated protocol's IPv6 error handler.

## Dependencies
Dependencies include IPv6 tunnel encapsulation core, UDP tunnel helpers, FOU/GUE common helpers, IPv6 checksum helpers, inet6 protocol tables, and ICMPv6 error skb layout.

## Integration points
The module registers FOU and GUE encapsulation ops for IPv6 tunnels at module init. Tunnel devices using these encapsulation types call the build and error handlers through the IP6 tunnel encapsulation registry.

## Risks
ICMP error parsing operates on quoted packets and must carefully pull enough data before reading UDP/GUE fields. Recursive UDP-in-GUE error handling is intentionally rejected. When the config option is disabled, registration stubs return success but provide no ops.

## Test/build signals
Build signals are module init registration and `MODULE_DESCRIPTION("Foo over UDP (IPv6)")`. Tests should cover FOU and GUE header construction with checksum and no-checksum flags, source-port generation, GUE version 0 and direct version 1 error dispatch, malformed/truncated GUE errors, and rollback if GUE registration fails after FOU succeeds.
