# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/tc_netkit.c

## Purpose
This selftest validates BPF attachment to netkit devices. It covers primary and peer attach points, link and fd-based attachment APIs, L2/L3 netkit modes, policy and scrub settings, packet type propagation, neighbor behavior, and packet metadata such as mark, priority, headroom, and tailroom.

## Important APIs/data structures
- `create_netkit()` builds an `RTM_NEWLINK` netkit device with rtnetlink attributes such as `IFLA_NETKIT_POLICY`, `IFLA_NETKIT_PEER_POLICY`, `IFLA_NETKIT_MODE`, scrub options, and optional headroom/tailroom.
- `bpf_program__attach_netkit()` attaches link-based programs using `bpf_netkit_opts`.
- `bpf_prog_attach_opts()` and `bpf_prog_detach_opts()` test fd-based attachment to `BPF_NETKIT_PRIMARY` and `BPF_NETKIT_PEER`.
- `__send_icmp()` generates ICMP packets bound to the netkit primary device with mark and priority set.
- Local `struct icmphdr` and `struct iplink_req` model the test packet and rtnetlink request.

## Control flow
The setup path creates a netkit pair, assigns addresses, optionally moves the peer into a namespace, and brings interfaces up. Basic and multi-link tests attach `test_tc_link` programs to primary or peer attach points, query ordering and revision, then send ICMP to prove execution. Option tests mirror the fd-based TCX option behavior. Neighbor tests send to an address without a neighbor entry to distinguish L2 ARP and L3 packet handling. Packet-type tests combine netkit attachment with TCX ingress on the peer after namespace movement. Scrub tests assert that mark/priority are preserved only when scrub is disabled and that configured headroom/tailroom appears in BSS.

## Dependencies
The file depends on `test_tc_link.skel.h`, `netlink_helpers.h`, `tc_helpers.h`, rtnetlink support for netkit, `ip netns`, ICMP datagram sockets, and sysctl access to `net.ipv4.ping_group_range`.

## Integration points
It links the netkit driver attach points to the same multi-program query/count machinery used by TCX. It also integrates packet generation with BPF BSS observations for Ethernet visibility, packet type, scrubbed metadata, and room adjustments.

## Risks
The test is highly dependent on kernel netkit support and privileges to create devices and namespaces. Device names `nk0`, `nk1`, and namespace `foo` must not collide with external state. Packet metadata expectations differ by L2/L3 mode and scrub setting, so driver behavior changes can affect assertions.

## Test/build signals
Passing signals include successful rtnetlink device creation, nonzero ifindexes, expected program/link ids from `bpf_prog_query_opts()`, successful ICMP sends, correct `seen_*` BSS flags, and zero program counts after destroying the skeleton and netkit device.
