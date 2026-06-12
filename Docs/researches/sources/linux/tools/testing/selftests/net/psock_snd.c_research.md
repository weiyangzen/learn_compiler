# Research: sources/linux/tools/testing/selftests/net/psock_snd.c

## Purpose

`psock_snd.c` is a packet-socket transmit regression test. It crafts Ethernet/IP/UDP packets, sends them through AF_PACKET raw or datagram sockets under different options, and verifies delivery to a UDP receiver or expected failure.

## Important APIs/Data Structures

- Global config flags model command-line options: bind, datagram mode, qdisc bypass, VLAN, virtio-net header, checksum offload, bad checksum offset, GSO, payload length, truncation, interface, MTU, and port.
- `tbuf` and `rbuf` hold transmit and receive packets up to virtio header plus Ethernet max MTU.
- Builders include `build_vnet_header()`, `build_eth_header()`, `build_ipv4_header()`, `build_udp_header()`, and `build_packet()`.
- Runtime helpers include `do_bind()`, `do_send()`, `do_tx()`, `setup_rx()`, and receive validation.

## Control Flow

The program parses options, opens a UDP receive socket bound to the configured port, then opens a packet socket for transmission. Depending on flags, it binds to an interface, enables `PACKET_QDISC_BYPASS` or `PACKET_VNET_HDR`, crafts a packet, optionally truncates it, and sends via `write()` or `sendto()`. The receive side checks whether a UDP payload arrives and matches expected content.

## Dependencies

It depends on AF_PACKET, IPv4/UDP headers, optional virtio-net header support, VLAN framing constants, packet qdisc bypass, GSO/checksum offload handling, and `psock_lib.h` constants.

## Integration Points

The shell wrapper `psock_snd.sh` drives this binary through functional and bounds combinations. The binary integrates with the kernel packet transmit path, packet socket validation, loopback or selected interface routing, and UDP receive delivery.

## Risks

Header offsets are hand-built and must stay consistent with kernel validation. Some options are expected to fail; a shell wrapper must invert those cases. GSO and checksum-offload tests depend on virtio-net metadata interpretation. Running outside an isolated namespace could collide on UDP port 8000.

## Test/Build Signals

The program prints transmit sizes and exits nonzero on socket, setsockopt, send, receive, or payload mismatch errors. Successful runs are usually orchestrated by `psock_snd.sh`, which also asserts known invalid cases fail.
