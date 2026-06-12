# Research: sources/linux/samples/bpf/sockex1_user.c

## Purpose
Loads `sockex1_kern.o`, attaches it to a loopback raw socket, generates ping traffic, and prints byte counters by protocol.

## Important APIs/Data Structures
Uses libbpf object/program/map handles, `open_raw_sock`, and protocol keys `IPPROTO_TCP`, `IPPROTO_UDP`, and `IPPROTO_ICMP`.

## Control Flow
`main` opens `<argv0>_kern.o`, sets the first program type to socket filter, loads it, finds `my_map`, attaches program fd to a raw loopback socket, launches ping, then reads and prints selected counters five times.

## Dependencies
Depends on libbpf, raw sockets, loopback, ping, and paired kernel object.

## Integration Points
Pairs with `sockex1_kern.c` as the user half of the socket example.

## Risks
Uses `assert` for socket attach and map lookups. It does not close object/socket or ping pipe explicitly.

## Test/Build Signals
Expected output is TCP/UDP/ICMP byte lines, with ICMP growing during ping.
