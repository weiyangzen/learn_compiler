# Research: sources/linux/tools/testing/selftests/net/ipv6_flowlabel.c

## Purpose
This executable validates IPv6 flowlabel data-path behavior: sending with no explicit label, sending with an `IPV6_FLOWINFO` control message, optional `IPV6_FLOWINFO_SEND`, and optional ICMPv6 ping socket behavior.

## Important APIs and Data Structures
Global options select the label, ping-socket mode, and `IPV6_FLOWINFO_SEND`. `addr` is the loopback destination on port 8000. `do_send()` builds either a data payload or ICMPv6 echo request and optionally attaches an `IPV6_FLOWINFO` cmsg. `do_recv()` validates payload and received flowlabel cmsg. `flowlabel_get()` creates an exclusive flowlabel through `IPV6_FLOWLABEL_MGR`.

## Control Flow
`main()` parses options, opens IPv6 datagram sockets, connects the sender, binds the receiver unless ping mode reuses one socket, creates the requested flowlabel, enables `IPV6_FLOWINFO` reception, checks `net.ipv6.auto_flowlabels`, sends and receives a no-label packet with expectations based on that sysctl, optionally enables `IPV6_FLOWINFO_SEND`, then sends and receives a packet expected to carry the configured label.

## Dependencies
It depends on IPv6 datagram sockets, flowlabel manager UAPI, `/proc/sys/net/ipv6/auto_flowlabels`, optional ping socket privileges, and `IPV6_FLOWINFO_SEND` support.

## Integration Points
`ipv6_flowlabel.sh` runs this binary in fresh namespaces with different sysctl combinations, including auto-flowlabels, ping sockets, and flowinfo-send.

## Risks
Flowlabel behavior is sysctl-sensitive, so direct runs outside the wrapper can be misleading. Ping mode depends on `ping_group_range` and flowlabel reflection configuration. Some libc/kernel header combinations require local fallback defines for option numbers.

## Test/Build Signals
Build requires IPv6 and Linux flowlabel headers. Runtime success exits zero after logging send/receive labels; failures call `error(1, ...)` for socket, sysctl, cmsg, payload, or label mismatches.
