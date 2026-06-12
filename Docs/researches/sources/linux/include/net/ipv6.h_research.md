# Research: sources/linux/include/net/ipv6.h

## Purpose
This header is the broad IPv6 core contract. It defines next-header constants, address type/scope helpers, fragmentation state, statistics macros, transmit options, flow labels, control-message cookies, address utilities, flowlabel generation, packet input/output APIs, extension header parsing, socket option hooks, multicast APIs, and proc/sysctl integration.

## Important APIs and Data Structures
- Constants define IPv6 next-header values, default hop limits, extension-header limits, address type/scope flags, fragmentation flags, and flowlabel masks.
- `struct frag_hdr`, `struct ip6_fraglist_iter`, and `struct ip6_frag_state` support IPv6 fragmentation and fragment-list preparation.
- `struct ipv6_txoptions`, `struct ip6_flowlabel`, `struct ipv6_fl_socklist`, and `struct ipcm6_cookie` model per-packet/per-socket transmit options, flow labels, and ancillary data.
- Address helpers cover type/scope checks, prefix operations, equality, masked compare, hashing, loopback, v4-mapped, multicast, ORCHID, diff, and endian conversion.
- APIs cover receive, output, local output, forwarding, append/push/flush pending data, dst lookup, extension header scanning, socket options, datagram connect, error queues, bind/ioctl/sendmsg/recvmsg, multicast source filters, proc/sysctl setup, and socket convenience setters.

## Control Flow
Incoming packets enter `ipv6_rcv`, complete through `ip6_rcv_finish`, and are delivered by `ip6_input`, `ip6_mc_input`, or `ip6_protocol_deliver_rcu`. Output callers build flow/cork/options state, use `ip6_append_data` or `ip6_make_skb`, select a dst, push extension headers, then call `ip6_local_out` or `ip6_output`. Flowlabel helpers may auto-generate labels from skb/flow hashes when sysctls and socket flags permit.

## Dependencies
The header depends on IPv6 UAPI, hardirq, jhash, refcounts, deferred static keys, inet6 device state, flow and dissector structures, DSCP helpers, SNMP stats, namespace hash, and sockets. Many behaviors are gated by `CONFIG_IPV6`, `CONFIG_PROC_FS`, and `CONFIG_SYSCTL`.

## Integration Points
It is used by IPv6 transport sockets, ICMPv6, multicast, routing, fragmentation, raw sockets, proc/sysctl registration, flow dissector users, tunnel users, and device statistics. It connects socket options to packet construction and route lookup through `flowi6`, `ipv6_pinfo`, and `rt6_info`.

## Risks
Inline address helpers assume valid prefix lengths and sometimes rely on efficient unaligned access or endian-specific casts. Flowlabel generation can expose hash-derived values, so it rotates and masks hashes before wire use. `txopt_get` and `txopt_put` require correct refcount and RCU pairing. Socket setters lock selectively, so callers must respect locking expectations.

## Test and Build Signals
Build with IPv6 enabled/disabled, procfs, sysctl, and architectures with/without efficient unaligned access. Runtime signals include IPv6 send/receive, extension header parsing limits, fragmentation, flowlabel socket options, auto flow labels, multicast joins/source filters, datagram connect, error queue delivery, and address helper self-tests.
