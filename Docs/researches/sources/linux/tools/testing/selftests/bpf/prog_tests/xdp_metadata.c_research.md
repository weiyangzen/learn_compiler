# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/xdp_metadata.c

## Purpose
Tests XDP RX/TX metadata with AF_XDP sockets, VLAN/RSS/timestamp metadata, checksum offload, dev-bound restrictions, and freplace attachment to a device-bound XDP program.

## Important APIs/Data Structures
Defines `struct xsk` wrapping UMEM, fill/completion/TX/RX rings, and socket. Uses `xdp_metadata` and `xdp_metadata2` skeletons, `xsk_umem__create`, `xsk_socket__create`, xsk ring APIs, `struct xsk_tx_metadata`, `struct xdp_meta`, `bpf_program__set_ifindex`, `BPF_F_XDP_DEV_BOUND_ONLY`, and XDP/AF_XDP map updates.

## Control Flow
The test builds TX/RX namespaces with a veth pair and VLAN, opens an RX AF_XDP socket, loads a dev-bound XDP program, verifies dev-bound programs cannot be placed in prog arrays or devmaps, attaches RX XDP, maps the XSK socket, opens TX AF_XDP, sends an AF_XDP packet and validates RX metadata/checksum, sends a UDP packet through the network stack and validates RSS/VLAN metadata, then loads an freplace skeleton attached to the RX program and checks it is called.

## Dependencies
Depends on AF_XDP, veth, VLAN, netns, XDP driver mode, `xsk.h`, `xdp_metadata.h`, `network_helpers.h`, and both metadata skeletons.

## Integration Points
Integrates XDP metadata kfuncs/helpers, AF_XDP UMEM metadata areas, netdev offloads, dev-bound program restrictions, map update validation, and freplace.

## Risks
High dependency on driver-mode veth metadata support, timestamp/hash availability, VLAN offload behavior, checksum constants, and AF_XDP ring timing. The freplace wait loop is short and currently uses a retry condition that may be fragile.

## Test/Build Signals
Success includes AF_XDP socket setup, expected map-update rejections for dev-bound programs, nonzero RX/TX timestamps and hash, correct VLAN ID/proto for stack packets, expected UDP checksum for AF_XDP TX, completion queue timestamp, and freplace BSS `called` becoming nonzero.
