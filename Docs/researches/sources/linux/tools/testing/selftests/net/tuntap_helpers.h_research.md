# Research: sources/linux/tools/testing/selftests/net/tuntap_helpers.h

## Purpose
`tuntap_helpers.h` provides inline networking helpers for tuntap-related selftests. It wraps YNL rtnetlink operations for addresses, neighbors, routes, and links, and provides packet/header builders for Ethernet, IPv4, IPv6, UDP, Geneve, checksums, and virtio-net tunnel metadata.

## Important APIs/Data Structures
Important functions include `ip_addr_add`, `ip_neigh_add`, `ip_route_get`, `ip_link_add`, `ip_link_del`, `build_eth`, `build_ipv4_header`, `build_ipv6_header`, `build_geneve_header`, `build_udp_packet`, and `build_virtio_net_hdr_v1_hash_tunnel`. The file uses YNL request/response types from `rt-route-user.h`, `rt-addr-user.h`, `rt-neigh-user.h`, and `rt-link-user.h`. It defines defaults such as `GENEVE_HLEN`, `PKT_DATA`, `TUNTAP_DEFAULT_TTL`, and `TUNTAP_DEFAULT_IPID`.

## Control Flow
The rtnetlink helpers allocate a YNL socket, allocate a request, fill the netlink header and attributes, call the generated request function, free request/response objects, and destroy the socket. Packet builders write sequential headers into caller-provided buffers and return the number of bytes consumed. Checksum helpers sum pseudo-header and UDP payload data and finish with one's-complement folding.

## Dependencies
Depends on Linux UAPI headers, `ynl.h`, generated YNL rtnetlink bindings, `if_nametoindex`, and standard network header definitions. Callers must provide correctly sized buffers and valid interface names.

## Integration Points
`tun.c` uses this header for device configuration and packet construction. The YNL build rules in `ynl.mk` are the likely build integration path for the generated headers and `libynl.a`.

## Risks
All functions are `static inline`, so ABI risk is low but compile-time dependency risk is high. Buffer bounds are caller-controlled; packet builders assume enough space. `build_udp_packet_csum` assumes IP addresses are located immediately before the UDP header, which must remain true for callers. YNL request failures return `-1` with limited diagnostics.

## Test/Build Signals
There is no standalone test. Build success of users such as `tun.c` indicates generated YNL headers and libraries are present. Runtime success is reflected by tuntap fixture setup and packet validation passing.
