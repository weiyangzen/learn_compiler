# Research: sources/linux/net/ipv4/arp.c

## Purpose
This file implements IPv4 Address Resolution Protocol support. It integrates ARP with the generic neighbour table, creates and transmits ARP requests/replies, processes inbound ARP packets including proxy and gratuitous ARP behavior, handles ARP ioctls, exposes `/proc/net/arp`, and registers netdevice event handling.

## Important APIs and Data Structures
- `arp_tbl` is the exported `struct neigh_table` for IPv4 neighbour entries.
- Neighbour operation tables `arp_generic_ops`, `arp_hh_ops`, and `arp_direct_ops` select output behavior based on device capabilities and neighbour state.
- Exported helpers include `arp_send()`, `arp_create()`, `arp_xmit()`, and `arp_invalidate()`.
- `arp_packet_type` registers the `ETH_P_ARP` receive handler `arp_rcv()`.
- `arp_ioctl()` implements `SIOCSARP`, `SIOCDARP`, and `SIOCGARP`.
- Procfs support uses `arp_seq_ops` to render neighbour and proxy-neighbour entries.

## Control Flow
Neighbour construction selects direct/no-ARP behavior for loopback, point-to-point, multicast, broadcast, and devices without header ops; otherwise it clones device ARP parameters and assigns neighbour output operations. Solicitation chooses a source address according to `arp_announce`, decides whether to unicast, call user-space app solicitation, or broadcast, and sends an ARP request.

Transmit helpers build hardware and ARP protocol headers in `arp_create()`, then pass the skb through `NF_ARP_OUT` in `arp_xmit()`. Receive starts in `arp_rcv()`, which ignores no-ARP/otherhost/loopback packets, validates header lengths, clears neighbour control data, and runs `NF_ARP_IN` before `arp_process()`. `arp_process()` validates hardware/protocol types, extracts sender/target addresses, rejects multicast/loopback targets and configured gratuitous ARP drops, handles duplicate-address-detection probes, replies for local addresses, handles proxy ARP/PVLAN forwarding cases, and updates neighbour entries for accepted replies/requests.

User ioctl flow copies `struct arpreq`, checks capability for mutation, validates AF_INET and netmask semantics, resolves the target device, and sets/deletes/gets neighbour or proxy-neighbour entries under RTNL/RCU as appropriate.

## Dependencies
The file depends on the generic neighbour subsystem, IPv4 routing and address classification, netdevice header operations, netfilter ARP hooks, procfs/seq_file, device notifier infrastructure, pernet operations, and optional AX.25/FDDI/FireWire/NETROM support.

## Integration Points
`arp_init()` initializes the neighbour table, registers the ARP packet handler, pernet proc operations, optional sysctl neighbour parameters, and netdevice notifier. `af_inet.c` calls `arp_init()` during IPv4 stack initialization. IPv4 routing and neighbour output paths use `arp_tbl` and `arp_solicit()` for address resolution.

## Risks
ARP behavior is controlled by many per-interface sysctls (`arp_ignore`, `arp_accept`, `arp_filter`, proxy ARP, PVLAN, no-carrier eviction), so behavior changes can regress real deployments. Packet parsing is device-type-specific and must maintain correct hardware length assumptions. Proxy ARP queues and neighbour updates require careful skb ownership and dst cleanup. The inspected snapshot contains duplicated tokens (`else else`, duplicate `ar_hln` assignment), which are build/style signals if compiling this exact file.

## Test and Build Signals
Build signals include core IPv4 compilation, optional procfs and sysctl branches, and optional AX.25/FDDI paths. Runtime tests should cover ARP request/reply generation, neighbour table updates, `ip neigh`/ioctl operations, `/proc/net/arp`, gratuitous ARP acceptance/drop settings, proxy ARP and PVLAN behavior, netdevice address/carrier changes, and netfilter ARP hooks.
