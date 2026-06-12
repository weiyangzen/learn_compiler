# Research: sources/linux/tools/testing/selftests/bpf/progs/xdping_kern.c

## Purpose
This file implements the kernel BPF side of `xdping`. It can act as a client that records round-trip times and emits the next ICMP echo request, or as a server that converts echo requests into replies.

## Important APIs/Data Structures
It defines `ping_map`, a hash map keyed by remote IPv4 address and storing `struct pinginfo` from `xdping.h`. Helpers include `bpf_ktime_get_ns` for timing and `bpf_csum_diff` for checksum recomputation.

## Control Flow
`icmp_check` validates Ethernet, IPv4, ICMP protocol, expected ICMP payload length, and requested ICMP type. The client path accepts echo replies, looks up state by source address, records elapsed time into the first empty slot, stops when count is reached, otherwise rewrites the packet into the next echo request and returns `XDP_TX`. The server path accepts echo requests, swaps MAC/IP addresses, changes the ICMP type to reply, recomputes checksum, and returns `XDP_TX`.

## Dependencies
It depends on Ethernet, IPv4, ICMP headers, endian helpers, `bpf_compiler.h`, `xdping.h`, and XDP packet write permissions.

## Integration Points
Userspace seeds `ping_map` with `struct pinginfo` state and reads it back for latency results. The XDP programs are attached to interfaces participating in the ping exchange.

## Risks
Only fixed-size IPv4 ICMP echo packets are supported. The client loop is unrolled and bounded by `XDPING_MAX_COUNT`, so changes to the state structure or count constants need verifier-aware updates.

## Test/Build Signals
Expected signal is successful BPF load, XDP_TX replies from the server, client map updates with elapsed nanoseconds, and pass-through for packets outside the expected ICMP shape.
