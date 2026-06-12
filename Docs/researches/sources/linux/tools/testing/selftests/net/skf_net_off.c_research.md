# Research: sources/linux/tools/testing/selftests/net/skf_net_off.c

## Purpose
`skf_net_off.c` verifies classic socket filter offsets `SKF_NET_OFF` and `SKF_AD_OFF` when receiving IPv6 UDP traffic injected through a TAP device, including optional NAPI fragment mode.

## Important APIs and Data Structures
Global configuration flags are `cfg_do_filter`, `cfg_do_frags`, `cfg_dst_port`, and `cfg_ifname`. Key functions are `tun_open`, `sk_set_filter`, `raw_open`, `tun_write`, `raw_read`, and `parse_opts`. The filter program loads packet type, IPv6 next-header, and UDP destination port using `struct sock_filter` instructions.

## Control Flow
The program parses `-i`, optional `-f`, and optional `-F`. It opens a raw IPv6 UDP socket, attaches the BPF filter when requested, opens the named TAP device with optional `IFF_NAPI | IFF_NAPI_FRAGS`, writes a crafted Ethernet/IPv6/UDP packet to the TAP fd, reads the UDP header and payload from the raw socket, validates length, then closes both descriptors.

## Dependencies
It depends on `/dev/net/tun`, TAP device setup, raw IPv6 sockets, classic BPF socket filters, Linux filter offset extensions, `writev`, `recvmsg`, and the namespace/device setup performed by `skf_net_off.sh`.

## Integration Points
The C binary is driven by `skf_net_off.sh`, which prepares the TAP interface, disables GRO and early demux, and runs no-filter, filtered-linear, and filtered-fragment cases.

## Risks
Raw sockets and TUN/TAP require privileges. The crafted packet has a zero UDP checksum, so behavior depends on the raw receive path used by the test. Incorrect namespace setup, GRO state, or early demux settings can hide the offset behavior being tested.

## Test/Build Signals
Success prints `OK` to stderr after `raw recv: 0xabababab`. Missing interface argument, failed filter attach, failed TUN open, or unexpected raw receive length terminates via `error(1, ...)`.
