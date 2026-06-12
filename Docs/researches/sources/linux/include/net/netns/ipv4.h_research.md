# Research: sources/linux/include/net/netns/ipv4.h

## Purpose
Defines the large IPv4 per-network-namespace state block: hot-path TCP/IP sysctls, ICMP rate limiting, routing tables, device configuration, fragment queues, peer cache, local port policy, multicast/autojoin sockets, and many TCP/UDP/route knobs.

## Important APIs/Data Structures
Important structures include `local_ports`, `ping_group_range`, `inet_timewait_death_row`, optional multipath hash seed, `udp_tunnel_gro`, and `struct netns_ipv4`. The namespace struct is organized with cacheline groups for TX, RX, and TX/RX readonly hot-path sysctls and then contains routing, FIB, sysctl header, devconf, peer, fqdir, ICMP, port, TCP, UDP, and optional feature fields.

## Control Flow
Namespace initialization seeds sysctls, death-row state, FIB tables, device configuration, fragment queues, and sockets. Packet transmit/receive hot paths read cacheline-grouped sysctls, routing paths consult FIB fields, ICMP uses global credit/stamp, and control paths update sysctls and table state.

## Dependencies
Depends on UID/GID types, inet fragments, RCU, seqlocks, siphash, route/FIB structures, sockets, timers, optional UDP tunnel GRO, multiple routing tables, classid, L3 master device, and sysctl support.

## Integration Points
Embedded in `struct net` as IPv4 protocol state and consumed by TCP, UDP, ICMP, routing, multicast, raw sockets, and sysctl code.

## Risks
Cacheline grouping is documented and should be updated when hot fields change. Many fields are conditional; direct users must match Kconfig guards. Routing and sysctl fields are namespace-wide and can change packet behavior immediately. Local port range state includes warning state and must be updated consistently.

## Test/Build Signals
Build signals include many IPv4 feature combinations. Runtime signals include per-namespace TCP/IP sysctls taking effect, FIB table behavior, ICMP rate limiting, UDP tunnel GRO sockets, fragment queue management, and local port range enforcement.
