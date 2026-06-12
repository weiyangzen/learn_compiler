# Research: sources/linux/tools/testing/selftests/drivers/net/hw/xdp_metadata.py

## Purpose
This selftest validates device-bound XDP metadata kfunc support, currently focusing on `bpf_xdp_metadata_rx_hash()`. It loads a BPF program, sends TCP or UDP traffic, and verifies that the BPF maps report a nonzero RSS hash and L4 hash type.

## Important APIs and Data Structures
`_load_xdp_metadata_prog()` uses `bpftool prog loadall ... type xdp xdpmeta_dev <ifname>`, pins programs under `/sys/fs/bpf/xdp_metadata_test`, attaches the selected program with `xdpdrv`, and discovers map IDs. BPF map constants mirror enums in `xdp_metadata.bpf.c`, including setup port and RSS result keys.

## Control Flow
Each protocol variant first checks `NetdevFamily.dev_get()` for `xdp-rx-metadata-features` containing `hash`. The test loads `xdp_rss_hash`, writes the chosen port into `map_xdp_setup`, sends one probe packet from the remote host, dumps `map_rss`, and asserts packet count, zero error count, nonzero hash value, and an L4 bit in hash type.

## Dependencies
The test depends on a compiled `xdp_metadata.bpf.o`, bpftool, BPF filesystem, native XDP driver mode, device-bound XDP metadata kfunc support, remote `socat`, and netdev generic netlink metadata-feature reporting.

## Integration Points
It bridges netdev metadata feature discovery, BPF program load/attach, BPF map manipulation helpers, and live network traffic. It validates both the driver's XDP metadata implementation and the user-facing feature advertisement.

## Risks
Failure to load the BPF program is treated as skip, which can hide setup problems such as missing object files. The test assumes map names in the BPF object remain `map_xdp_setup` and `map_rss`. Native XDP attachment can disrupt existing XDP programs but is deferred off after the case.

## Test and Build Signals
Passing signals are at least one packet seen by the map, zero kfunc error count, nonzero hash, and `XDP_RSS_L4` set. Skips occur for missing metadata feature advertisement or failed device-bound BPF load.
