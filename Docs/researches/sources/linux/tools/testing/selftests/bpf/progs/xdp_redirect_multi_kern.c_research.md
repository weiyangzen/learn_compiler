# Research: sources/linux/tools/testing/selftests/bpf/progs/xdp_redirect_multi_kern.c

## Purpose
This XDP program set tests multi-target redirect behavior using devmap and devmap-hash maps. It also tests a second-stage devmap program that rewrites source MAC addresses.

## Important APIs/Data Structures
Maps include `map_all` (`BPF_MAP_TYPE_DEVMAP`), `map_egress` (`BPF_MAP_TYPE_DEVMAP_HASH`), `mac_map` for egress MAC addresses, and `redirect_flags` keyed by EtherType. Programs use `bpf_redirect_map` and `ctx->ingress_ifindex`/`ctx->egress_ifindex`.

## Control Flow
`xdp_redirect_map_multi_prog` validates the Ethernet header, reads optional flags from `redirect_flags`, and chooses defaults by protocol: IPv4 broadcasts excluding ingress, IPv6 redirects to the ingress key by default, and other protocols broadcast. `xdp_redirect_map_all_prog` redirects to all `map_egress` entries. `xdp_devmap_prog` runs as an `xdp/devmap` program and rewrites the source MAC from `mac_map[egress_ifindex]` when present.

## Dependencies
It depends on devmap and devmap-hash support, Ethernet/IP protocol constants, endian helpers, and XDP devmap program attachment.

## Integration Points
Userspace tests populate maps with interfaces, redirect flags, and MAC addresses, then observe packet fanout and second-stage devmap execution.

## Risks
The default behavior differs by protocol and can be surprising if `redirect_flags` is absent. Incorrect egress map keys or MAC map entries can make redirects appear to fail at the packet-observation layer.

## Test/Build Signals
Expected signals are successful BPF load, `bpf_redirect_map` actions according to flags, and source MAC replacement in packets processed by the devmap program.
