# Research: sources/linux/tools/testing/selftests/net/lib/gro.c

## Purpose
`gro.c` is a low-level GRO/GSO packet test helper. It generates and receives carefully crafted Ethernet/IP/TCP packets to validate GRO aggregation, flush behavior, option handling, fragments, encapsulation, ordering, capacity limits, and timed transmission.

## Important APIs/Data Structures
- Global options select protocol family, interface, MACs, sender/receiver mode, encapsulation, TCP offset, header length, flow count, txtime, and test name.
- Constants such as `DPORT`, `SPORT`, `PAYLOAD_LEN`, `NUM_PACKETS`, `MAX_MSS`, and `MAX_LARGE_PKT_CNT` define packet shapes and test sizes.
- Packet construction helpers include `fill_datalinklayer`, `fill_networklayer`, `fill_transportlayer`, `create_packet`, `create_capacity_packet`, and option/extension header builders.
- Sender cases include `send_data_pkts`, `send_large`, `send_ack`, `send_changed_*`, `send_fragment4/6`, `send_capacity`, and flush-id tests.
- Receiver cases include `bind_packetsocket`, `setup_sock_filter`, `check_recv_pkts`, and `check_capacity_pkts`.

## Control Flow
`main` parses arguments, then runs either `gro_sender` or `gro_receiver`. Sender mode creates a packet socket and emits a selected sequence of crafted frames. Receiver mode binds a packet socket, installs filters/timeouts/buffers, reads packets, and checks that GRO produced the expected packet count, payload sizes, and ordering.

## Dependencies
The helper depends on Linux packet sockets, Ethernet devices, TCP/IP header definitions, socket filters, optional `SO_TXTIME`, and test-controlled interface/MAC addressing. It requires privileges sufficient for raw packet sockets.

## Integration Points
It is built by `net/lib/Makefile` as `gro` and is used by networking selftests that need deterministic GRO stimulus rather than ordinary TCP traffic. `ksft_setup_loopback.sh` can provide a real-NIC loopback environment for GRO-focused tests.

## Risks
This file encodes many header offsets and packet invariants manually. Kernel GRO behavior is sensitive to NIC offload, MTU, timers, qdisc timing, and packet ordering, so environmental drift can create flakes. Some cases deliberately create malformed or fragmented inputs.

## Test/Build Signals
Build success produces the `gro` helper. Runtime success is a zero exit after receiver expectations match the sender scenario; verbose mode provides detailed packet diagnostics.
