# Research: sources/linux/include/net/ip.h

## Purpose
Declares core IPv4 networking interfaces: skb control block, send control messages, packet input/output, fragmentation, routing helpers, socket options, statistics, multicast mapping, defragmentation, and ICMP/error support.

## Important APIs/Data Structures
`struct inet_skb_parm` overlays `skb->cb` with input ifindex, compiled IP options, flags, and fragment max size. `struct ipcm_cookie` carries per-send control data. `struct ip_ra_chain` tracks router-alert listeners. Fragment helpers use `ip_fraglist_iter` and `ip_frag_state`. APIs cover receive, local delivery, output, fragmentation, append/make/push pending frames, datagram connect, unicast replies, SNMP stats, port ranges, PMTU/MTU decisions, IP ID selection, multicast MAC mapping, defrag users, options processing, socket cmsg/options, errors, and socket convenience setters.

## Control Flow
Receive enters `ip_rcv()`, delivers locally or forwards, may defragment by user category, and dispatches to protocol delivery. Transmit builds or appends data using cork state, selects routes and IDs, fragments if needed, and calls output. Socket control messages initialize `ipcm_cookie`, influence scope, options, TTL/TOS, GSO size, and outbound interface. Options and router-alert paths handle special packets before normal delivery.

## Dependencies
Depends on IP/skb/jhash/sockptr/static key support, `inet_sock`, route, SNMP, flow keys, flow dissector, namespace hash, lightweight tunnels, and DSCP helpers.

## Integration Points
Central to IPv4 TCP/UDP/raw sockets, forwarding, multicast, IP options, netfilter defrag users, routing metrics, ICMP error reporting, sysctl/proc setup, GRO/GSO checksum pseudo-header helpers, and socket option glue.

## Risks
`IPCB(skb)` shares `skb->cb`, so ownership and lifetime are critical. PMTU logic differs for forwarding, locked metrics, and socket PMTU discovery modes. IP ID selection uses socket-private counters when possible and global selection otherwise. Defrag user ranges include large conntrack windows and must not overlap accidentally.

## Test/Build Signals
Signals include IPv4 receive/forward/local-deliver, fragmentation and reassembly, socket sendmsg with cmsgs/options, PMTU discovery modes, multicast MAC mapping, SNMP counters, router-alert delivery, ICMP error queues, and socket option set/get behavior.
