# Research: sources/linux/tools/testing/selftests/net/lib/csum.c

## Purpose
`csum.c` is a packet generator and receiver helper for validating checksum behavior across IPv4/IPv6, UDP/TCP, encapsulated UDP, raw packet sockets, and inet sockets. It can transmit crafted packets and verify received checksum status and packet contents.

## Important APIs/Data Structures
- Global `cfg_*` options control address family, protocol, ports, payload, checksum corruption, zero-checksum behavior, TX/RX modes, encapsulation, interface, and timeout.
- `struct udp_encap_hdr` models the synthetic encapsulation header.
- Packet builders include `build_packet_ipv4`, `build_packet_ipv6`, `build_packet_udp`, `build_packet_tcp`, `build_packet_udp_encap`, and `build_packet`.
- Socket helpers include `open_inet`, `open_packet`, `send_inet`, `send_packet`, `recv_prepare_udp`, and `recv_prepare_packet`.
- Verification helpers include `recv_verify_csum`, protocol-specific packet verifiers, and `recv_get_packet_csum_status`.

## Control Flow
`main` parses options, seeds packet content, opens TX/RX sockets as requested, then calls `do_tx` and/or `do_rx`. TX builds packets with selected checksum variants and sends either through inet or packet sockets. RX binds/filter sockets, reads packets, parses network and transport headers, and validates checksum fields and ancillary checksum status.

## Dependencies
The helper depends on Linux networking UAPI headers, raw/packet socket privileges, `SOCK_DGRAM` or `SOCK_RAW` behavior, checksum offload semantics, and interface names/MAC addresses supplied by test scripts.

## Integration Points
It is built by `net/lib/Makefile` as `csum` and is intended for shell/Python selftests that need precise checksum stimulus. It complements XDP/GRO helpers by producing packets that exercise kernel receive and transmit checksum paths.

## Risks
The program hand-crafts headers and checksums, so alignment, byte order, pseudo-header length, or encapsulation mistakes can create misleading failures. Runtime depends on privilege, device configuration, and offload state. Packet-socket filters are tightly coupled to expected header offsets.

## Test/Build Signals
Build success requires kernel UAPI headers and a C compiler. Runtime pass signals are zero exit status after all requested packets are sent/received and checksum verification succeeds; errors print diagnostics and return nonzero.
