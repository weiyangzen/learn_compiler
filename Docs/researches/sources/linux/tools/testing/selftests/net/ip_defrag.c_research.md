# Research: sources/linux/tools/testing/selftests/net/ip_defrag.c

## Purpose
This executable stress-tests IPv4 and IPv6 fragment reassembly on loopback by sending raw fragmented UDP datagrams in varied orders, with duplicates and optional overlaps, then validating whether the UDP receiver sees the expected payload or a timeout.

## Important APIs and Data Structures
Global options select IPv4, IPv6, verbose, overlap, and permissive modes. `udp_payload` holds deterministic expected data and `ip_frame` is reused to build raw packets. Helpers compute IPv4/IPv6 UDP checksums, send one fragment, send a full fragmented datagram in several ordering patterns, receive and validate UDP payload, and run per-family tests.

## Control Flow
`main()` parses `-4`, `-6`, `-o`, `-p`, and `-v`, seeds `rand()`, prints the seed, and runs selected families. Each family opens a raw IP sender and UDP receiver, binds loopback, applies a short receive timeout, then iterates payload lengths up to `MSG_LEN_MAX`. Non-overlap mode tries many fragment sizes; overlap mode sends one overlap pattern per payload length and expects timeout unless permissive mode allows successful assembly.

## Dependencies
It depends on raw sockets, loopback addresses, IPv4/IPv6 fragment header semantics, UDP checksum generation, and socket receive timeouts. The companion shell script supplies namespace sysctls and netfilter variants.

## Integration Points
`ip_defrag.sh` runs this binary in an isolated namespace for IPv4, IPv6, overlap, and conntrack-assisted IPv6 reassembly paths.

## Risks
Randomized fragment order and lengths can make failures seed-dependent, although the seed is printed. Overlap behavior differs across reassembly paths, so permissive mode exists for netfilter dropping invalid fragments. Raw send may return `EPERM` for fragments blocked by policy and is tolerated.

## Test/Build Signals
Build requires standard networking headers. Runtime success prints `PASS` for each selected run; failures call `error(1, ...)` on send, receive, size, checksum, or data mismatches.
