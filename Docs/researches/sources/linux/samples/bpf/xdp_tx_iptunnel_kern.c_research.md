# Research: sources/linux/samples/bpf/xdp_tx_iptunnel_kern.c

## Purpose
- XDP sample that encapsulates selected IPv4 or IPv6 VIP traffic in a new IP tunnel header and returns `XDP_TX` to transmit it back out the ingress interface.

## Important APIs/Data Structures
- `rxcnt` is a per-CPU array of protocol counters.
- `vip2tnl` is a hash map from `struct vip` to `struct iptnl_info`.
- `count_tx()`, `get_dport()`, and `set_ethhdr()` provide counter, transport parsing, and Ethernet rewrite helpers.
- `handle_ipv4()` and `handle_ipv6()` match VIPs, call `bpf_xdp_adjust_head()`, build outer IP headers, and return `XDP_TX`.
- `_xdp_tx_iptunnel()` in `SEC("xdp.frags")` dispatches by Ethernet protocol.

## Control Flow
- The entry program parses Ethernet and chooses IPv4 or IPv6 handling.
- Handlers build a VIP key from protocol, destination address, and destination port, then look up tunnel info.
- On a hit with matching tunnel family, the packet head is expanded, Ethernet and outer IP headers are written, counters increment, and `XDP_TX` transmits the encapsulated packet.
- Non-matching VIPs pass; malformed packets drop.

## Dependencies
- Depends on XDP fragment-capable section support, `bpf_xdp_adjust_head()`, per-CPU maps, hash maps, and packet UAPI headers.
- Requires user space to populate `vip2tnl` with correctly ordered keys and tunnel metadata.

## Integration Points
- Loaded and configured by `xdp_tx_iptunnel_user.c`.
- Shares `struct vip` and `struct iptnl_info` with user space through `xdp_tx_iptunnel_common.h`.

## Risks
- The sample only supports v4-in-v4 and v6-in-v6 paths described by the tunnel info.
- Head adjustment can fail if there is insufficient headroom, causing drops.
- Manual IP checksum/header construction is byte-order sensitive.

## Test/Build Signals
- Runtime signal is increasing per-protocol counters and tunneled packets transmitted with `XDP_TX`.
- Build signal is BPF verifier acceptance of head adjustment and packet rewrite paths.
