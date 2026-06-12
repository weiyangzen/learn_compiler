# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sockmap_strp.c

## Purpose
This file tests sockmap stream parser behavior for TCP streams. It verifies complete packet framing, partial header/body handling, multiple framed packets in one skb, FIONREAD visibility, and verdict-based forwarding through a sockmap.

## Important APIs/data structures
The file defines packet constants for a 4-byte header and 6-byte body, a fixed packet payload, and `test_packet_num`. It uses `test_sockmap_strp` and `test_skmsg_load_helpers` skeletons, `bpf_prog_attach` with `BPF_SK_SKB_STREAM_PARSER` and `BPF_SK_SKB_STREAM_VERDICT`, `bpf_map_update_elem`, `xsend`, `recv_timeout`, and `ioctl(FIONREAD)`.

## Control flow
`sockmap_strp_init()` loads the skeleton, selects full or partial parser programs, selects pass or redirect verdict programs, and attaches both to the sock map. Individual subtests create socket pairs, insert sockets into the map, send framed data, and validate receive behavior. The partial-read test sends incomplete header and body pieces and expects no visible data until the complete frame arrives. The verdict test simulates reverse-proxy forwarding from one peer pair to another. `test_sockmap_strp()` registers the TCP and TCPv6 pass, FIONREAD, verdict, partial-read, multiple-packet, and dispatch cases.

## Dependencies
Dependencies include TCP sockets, `sockmap_helpers.h`, libbpf, generated sockmap stream-parser BPF skeletons, and timing helpers from the selftest framework.

## Integration points
The BPF parser and verdict programs are attached directly to the sockmap under test. Runtime BSS such as `verdict_max_size` controls dispatch behavior, while socket helper functions abstract family-specific pair creation.

## Risks
Parser behavior is timing-sensitive because data may already be queued before sockmap insertion. The helper `sockmap_strp_consume_pre_data()` has an explicit retry for `EAGAIN`. Partial reads, FIONREAD, and workqueue scheduling are likely areas for flakiness if kernel stream-parser internals change.

## Test/build signals
Successful build requires `test_sockmap_strp.skel.h` and helper skeleton generation. Runtime pass signals are full-frame receive lengths, byte-for-byte payload equality, no data before complete frames, correct FIONREAD byte counts, and successful repeated reads without deadlock or sequence errors.
