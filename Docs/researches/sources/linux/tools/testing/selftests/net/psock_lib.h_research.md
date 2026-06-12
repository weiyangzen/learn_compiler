# Research: sources/linux/tools/testing/selftests/net/psock_lib.h

## Purpose

`psock_lib.h` provides shared helpers for packet-socket selftests. It creates a deterministic UDP loopback sender/receiver pair, sends known payloads, validates received data, and offers a classic BPF filter that matches those packets.

## Important APIs/Data Structures

- `DATA_LEN`, `DATA_CHAR`, `DATA_CHAR_1`, and `PORT_BASE` define common payload and port constants.
- `pair_udp_setfilter(fd)` attaches a socket filter matching IPv4 UDP packets with expected length and payload bytes.
- `pair_udp_open(fds, port)` opens, binds, and connects a pair of UDP sockets on loopback.
- `pair_udp_send_char(fds, num, payload)` sends and receives `num` payloads and verifies byte equality.
- `pair_udp_send()` sends the default payload; `pair_udp_close()` closes both descriptors.

## Control Flow

Callers open UDP sockets with `pair_udp_open()`, optionally attach packet socket filters using `pair_udp_setfilter()` on their AF_PACKET socket, generate traffic with `pair_udp_send()` or `pair_udp_send_char()`, and close the pair. All helper failures are fatal and call `exit(1)`.

## Dependencies

The header depends on standard socket APIs, IPv4 loopback, `linux/filter.h` through users of `struct sock_filter`, and `kselftest.h` for `ARRAY_SIZE`.

## Integration Points

It is included by `psock_fanout.c`, `psock_snd.c`, and `psock_tpacket.c`. The hardcoded filter offsets match the packet layout produced by the helper payloads and loopback Ethernet/IP/UDP framing used by these tests.

## Risks

The BPF filter assumes fixed offsets and packet lengths. Header layout changes, VLAN insertion, or different packet socket semantics would make it drop valid test traffic. The send helper does not retry on `EINTR` or `EAGAIN`; the comment explicitly notes this simplification.

## Test/Build Signals

Consumers fail fast with clear `ERROR:` messages for socket, bind, connect, send, receive, or data mismatch failures. Correct use produces deterministic traffic for packet-socket tests.
