# Research: sources/linux/tools/testing/selftests/net/lib/xdp_metadata.bpf.c

## Purpose
This BPF object tests XDP RX metadata RSS hash support. It filters packets by optional protocol and destination port, calls `bpf_xdp_metadata_rx_hash`, and stores hash, type, packet count, or error count in a map.

## Important APIs/Data Structures
- `map_xdp_setup` is an array map keyed by `XDP_PORT` and `XDP_PROTO`.
- `map_rss` stores RSS hash result fields: hash, hash type, packet count, and error count.
- Local `enum xdp_rss_hash_type` mirrors a non-UAPI kernel enum.
- `get_dest_port` parses TCP/UDP destination ports.
- `xdp_rss_hash` is the `SEC("xdp")` program.

## Control Flow
The program parses Ethernet, IPv4/IPv6, and the first L4 header. It applies configured protocol and port filters. For matching packets it calls the metadata kfunc; errors increment `RSS_KEY_ERR_CNT`, while success updates hash/type and increments packet count. Packets always pass.

## Dependencies
It depends on BPF helper macros, XDP context access, the `bpf_xdp_metadata_rx_hash` kfunc, and kernel/device support for RX hash metadata.

## Integration Points
Built by `net/lib/Makefile` and controlled by Python/Bash tests through the exported maps, often using `lib/py/bpf.py`.

## Risks
The BPF code assumes no IPv6 extension header parsing and only looks at the immediate next header. Metadata kfunc availability and driver implementation vary, so tests must distinguish unsupported from incorrect behavior.

## Test/Build Signals
Build success produces `xdp_metadata.bpf.o`. Runtime success is a positive packet count and populated hash/type map entries; unsupported metadata increments the error counter.
