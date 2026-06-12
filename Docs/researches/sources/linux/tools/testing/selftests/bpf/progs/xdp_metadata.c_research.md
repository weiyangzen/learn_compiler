# Research: sources/linux/tools/testing/selftests/bpf/progs/xdp_metadata.c

## Purpose
This program tests XDP metadata export and redirect behavior for AF_XDP and devmap paths. It forwards UDP:8080 packets with custom metadata and provides a separate devmap redirect entry point.

## Important APIs/Data Structures
Maps include `xsk` (`BPF_MAP_TYPE_XSKMAP`), `prog_arr` (`BPF_MAP_TYPE_PROG_ARRAY`), and `dev_map` (`BPF_MAP_TYPE_DEVMAP`). It uses `struct xdp_meta` and metadata kfuncs for timestamp, RSS hash, and VLAN tag.

## Control Flow
`rx` parses Ethernet plus IPv4/IPv6 UDP, filters for destination port 8080, reserves metadata space, validates `data_meta`, populates metadata fields, substitutes a nonzero timestamp when the veth timestamp is zero, and redirects to AF_XDP by RX queue. `redirect` redirects the packet to `dev_map` by RX queue.

## Dependencies
It depends on `vmlinux.h`, `xdp_metadata.h`, libbpf helpers, endian helpers, XDP metadata kfuncs, AF_XDP, and devmap support.

## Integration Points
Userspace metadata tests load `rx`, may attach/replace related programs, populate XSK/dev maps, and inspect metadata in received AF_XDP frames. The `prog_arr` map is available for program-array based test orchestration.

## Risks
The parser accepts only simple IPv4/IPv6 UDP. Metadata kfuncs can return driver-dependent data, so tests should not overfit values except where the code normalizes zero timestamps.

## Test/Build Signals
Expected signals are successful BPF load, XDP pass for non-UDP:8080 traffic, XDP drop on metadata reservation failure, and AF_XDP redirect with metadata for matching packets.
