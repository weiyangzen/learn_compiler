# Research: sources/linux/drivers/net/gtp.c

## Purpose
`gtp.c` implements the Linux GPRS Tunnelling Protocol netdevice and generic-netlink control plane. It supports GTPv0 and GTPv1-U user-plane encapsulation/decapsulation, PDP context management, optional kernel-created UDP sockets for echo handling, rtnetlink device creation, and generic-netlink commands for adding, deleting, dumping, querying, and probing tunnels.

## Important APIs/data structures
- `struct pdp_ctx` represents one subscriber/PDP context. It stores GTPv0 TID/flow or GTPv1 input/output TEIs, address family, mobile-station address, peer address, backing UDP socket, owning netdev, transmit sequence, and RCU lifetime hooks.
- `struct gtp_dev` is per-netdev state: optional GTPv0 and GTPv1-U sockets, whether sockets were kernel-created, role (`GTP_ROLE_GGSN` or `GTP_ROLE_SGSN`), per-device hash tables for TEI/TID and subscriber address, and restart counter.
- `struct gtp_net` stores per-netns device list; `gtp_link_ops` registers the rtnetlink kind `"gtp"`.
- Receive helpers include `gtp_encap_recv()`, `gtp0_udp_encap_recv()`, `gtp1u_udp_encap_recv()`, `gtp_parse_exthdrs()`, and `gtp_rx()`.
- Transmit helpers include `gtp_dev_xmit()`, `gtp_build_skb_ip4()`, `gtp_build_skb_ip6()`, `gtp_build_skb_outer_ip4()`, `gtp_build_skb_outer_ip6()`, and GTP header push helpers.
- Generic-netlink commands are defined in `gtp_genl_ops` and the `gtp_genl_family`.

## Control flow
Module initialization seeds the hash salt, registers per-netns state, registers the rtnetlink link type, then registers the generic-netlink family. Rtnetlink newlink allocates hash tables, records role and restart count, and either creates kernel-owned UDP sockets or attaches existing userspace-provided UDP sockets. Socket callbacks point at `gtp_encap_recv()`.

Receive starts in the UDP encapsulation callback. The handler chooses v0 or v1-U based on UDP encap type, validates header version and message type, optionally responds to or reports echo messages when sockets were created by the kernel, determines the inner IP protocol, finds a PDP context by TID/TEI, parses v1 extension headers, and calls `gtp_rx()`. `gtp_rx()` verifies that the inner mobile-station address matches the PDP context according to the device role, pulls UDP/GTP headers, resets skb headers, accounts RX bytes, and injects into the network stack.

Transmit starts in `gtp_dev_xmit()`, which ensures headroom, identifies inner IPv4 or IPv6, looks up the PDP context by source or destination mobile address depending on role, routes to the peer over IPv4 or IPv6, performs loop and PMTU checks, prepends GTPv0 or GTPv1-U headers, then transmits with UDP tunnel helpers. PDP contexts are added, replaced in limited cases, deleted, dumped, and queried through generic-netlink commands. Deletes unlink from both hash tables and free with RCU after dropping socket references.

## Dependencies
The driver depends on UDP tunnel infrastructure, rtnetlink, generic netlink, per-netns generic storage, IPv4/IPv6 routing, ICMP/ICMPv6 PMTU feedback, RCU hash traversal, socket file descriptor lookup, and GTP UAPI definitions from `<linux/gtp.h>` and `<net/gtp.h>`. IPv6 support is conditional on `CONFIG_IPV6`; IPv6 PDP addresses are treated as /64 prefixes by the lookup and validation helpers.

## Integration points
Userspace creates `gtp` netdevices through rtnetlink attributes such as socket FDs, local bind addresses, hash size, role, socket creation mode, and restart count. PDP context control uses the `"gtp"` generic-netlink family with `GTP_CMD_NEWPDP`, `GTP_CMD_DELPDP`, `GTP_CMD_GETPDP`, and `GTP_CMD_ECHOREQ`; multicast notifications reuse the same fill helpers. UDP sockets can be owned by a userspace daemon or created by the kernel. The netdevice presents a point-to-point, no-ARP interface with normal netdev transmit semantics.

## Risks
Correctness hinges on matching PDP contexts by both address family and TEI/TID/address under RCU. Inconsistent netlink attributes can create wrong-address-family contexts, so validation in `gtp_pdp_add()` and lookup helpers is critical. Socket ownership differs between userspace-provided and kernel-created sockets; destroy paths must avoid leaks and stale `sk_user_data`. Echo handling is IPv4-only in the visible code paths. The v1 extension-header parser must reject malformed length chains to avoid bad pulls. PMTU and loop detection are essential because a route back to the same tunnel device would otherwise recurse.

## Test/build signals
Build signals include successful compilation with and without `CONFIG_IPV6`, rtnetlink alias `gtp`, and generic-netlink alias `"gtp"`. Runtime coverage should include creating devices with user sockets and kernel-created sockets, adding v0 and v1 PDP contexts, IPv4 and IPv6 mobile prefixes, packet decapsulation by TEI/TID, packet encapsulation by mobile address and role, echo request/response notification paths, PMTU-too-big behavior, delete/dump/get generic-netlink commands, and teardown of devices with live PDP contexts.
