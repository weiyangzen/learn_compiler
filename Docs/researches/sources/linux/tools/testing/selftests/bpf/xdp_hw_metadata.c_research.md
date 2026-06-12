# Research: sources/linux/tools/testing/selftests/bpf/xdp_hw_metadata.c

## Purpose
This functional test verifies XDP hardware metadata on real network hardware. It redirects UDP packets into AF_XDP sockets, prints RX metadata such as timestamp, RSS hash, and VLAN tag, can mirror packets back with TX metadata requests, and can configure launch-time offload paths.

## Important APIs/data structures
- Local `struct xsk` wraps UMEM memory, AF_XDP rings, and socket handles.
- Uses generated `xdp_hw_metadata` skeleton, `xsk.h` AF_XDP helpers, and `struct xdp_meta` from `xdp_metadata.h`.
- Uses `struct xsk_tx_metadata`, `XDP_TXMD_FLAGS_TIMESTAMP`, `XDP_TXMD_FLAGS_CHECKSUM`, `XDP_TXMD_FLAGS_LAUNCH_TIME`, and `XDP_TX_METADATA`.
- Uses ethtool timestamp ioctls, `tc`/`ethtool` shell commands, socket timestamping ancillary data, and libbpf XDP attach/map APIs.

## Control flow
`main` parses options, discovers RX queues, cleans existing qdisc/filter state, enables hardware timestamping, optionally configures mqprio/ETF/filters for launch time, opens one AF_XDP socket per RX queue, loads and attaches the XDP BPF program, populates the XSK map, and enters `verify_metadata`. The polling loop checks AF_XDP RX rings and a UDP socket, validates metadata, optionally builds a reply packet in TX UMEM, kicks TX, waits for TX completion metadata, releases RX descriptors, and refills the fill ring.

## Dependencies
The file depends on privileged network configuration, real NIC driver support for XDP driver mode, AF_XDP, hardware timestamping, optional zerocopy, optional multi-buffer mode, VLAN/offload controls, `tc`, `ethtool`, libbpf, and generated skeletons.

## Integration points
It integrates BPF metadata kfunc/program behavior with userspace AF_XDP rings and hardware offload configuration. `xdp_metadata.h` defines the metadata contract shared with BPF code, while `xsk.c` supplies socket/ring setup.

## Risks
- This is hardware and driver dependent; lack of timestamp, RSS, VLAN, launch-time, or zerocopy support changes results.
- Cleanup relies on command-line `tc`/`ethtool` operations and may leave state behind after abrupt termination before handlers run.
- Packet parsing assumes Ethernet plus IPv4/IPv6 UDP layouts sufficient for generated test packets.
- The shell-command helper uses formatted commands and `sudo`, which is brittle in automated environments.

## Test/build signals
Build signal is successful compilation with skeletons and AF_XDP helper code. Runtime signals include printed RX queue count, successful AF_XDP socket opens, XSK map population, XDP attach success, metadata printouts for received UDP 9091 packets, and TX completion timestamp output when replies are enabled.
