# Research: sources/linux/tools/testing/selftests/net/txring_overwrite.c

## Purpose
`txring_overwrite.c` verifies that consecutive sends through an AF_PACKET `PACKET_TX_RING` preserve original packet contents when mirrored back on loopback. It is a regression-style test for tx-ring slot reuse/overwrite behavior.

## Important APIs/Data Structures
The program uses AF_PACKET raw sockets, `struct tpacket_req`, `struct tpacket_hdr`, `PACKET_TX_RING`, `mmap`, `sendto`, and loopback interface lookup with `if_nametoindex`. Packet construction uses `struct ethhdr`, `struct iphdr`, and `struct udphdr`. Global constants define `eth_off` and a `cfg_frame_size` of 1000 bytes.

## Control Flow
`main` opens one receive AF_PACKET socket and one transmit AF_PACKET socket bound to `lo`. `setup_tx` configures a one-frame tx ring and maps it. `send_pkt` waits for the ring slot to become available, builds a packet with payload pattern `a`, marks it `TP_STATUS_SEND_REQUEST`, and kicks transmit with `sendto`; it repeats for payload pattern `b`. `read_verify_pkt` reads two mirrored packets from the receive socket and checks byte offset 60 for the expected payload character.

## Dependencies
Requires root or packet-socket capability, loopback interface availability, AF_PACKET support, tx-ring support, and Linux packet socket headers. It assumes `read` returns exactly the requested 100 bytes for each packet.

## Integration Points
This is a standalone selftests/net C program. It probes kernel packet socket behavior and does not use shared `lib.sh` or kselftest harness macros.

## Risks
The payload check uses a hard-coded offset and short read length, so header layout assumptions matter. The one-frame ring and back-to-back send sequence are intentional but make the test timing-sensitive if the tx ring does not become available. Any loopback or packet socket filtering behavior changes can alter observations.

## Test/Build Signals
A pass prints the two read payloads and exits 0. A mismatch prints `wrong pattern` and exits nonzero. Fatal setup/read errors terminate through `error(1, errno, ...)`.
