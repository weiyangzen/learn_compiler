# Research: sources/linux/tools/testing/selftests/net/netfilter/udpclash.c

## Purpose
This C helper stresses UDP conntrack clash resolution by sending many concurrent UDP datagrams from a single socket to the same remote tuple. It models resolver behavior that emits parallel requests sharing source and destination tuples.

## Important APIs/Data Structures
`THREAD_COUNT` is `128`. `struct thread_args` shares the destination sockaddr and socket fd with all threads. A volatile global `wait` acts as a simple start gate. The program uses pthreads, a nonblocking UDP socket, `sendto()`, `recvfrom()`, and IPv4 sockaddr handling.

## Control Flow
`main()` parses destination IP and port, opens a nonblocking UDP socket bound to wildcard local address, and calls `run_test()`. `run_test()` creates 128 threads, releases them together, joins them, and then receives replies until all expected responses arrive or a retry timeout is exceeded. It checks that replies come from the expected remote address and port.

## Dependencies
Build requires pthread support and standard socket headers. Runtime requires a UDP echo-like peer at the destination, IPv4 networking, and kernel conntrack if used by the surrounding test.

## Integration Points
The helper is referenced by comments to known conntrack clash-resolution changes and is meant to be run under netfilter selftest topologies where conntrack observes the parallel datagrams.

## Risks
The start gate is a busy-wait on a volatile integer rather than a synchronization primitive; this is acceptable for stress but CPU-intensive. Nonblocking receives use a fixed retry loop of roughly five seconds, so slow peers can cause false failures.

## Test/Build Signals
The program prints `got N of 128 replies`. Exit status is `0` only if all replies arrive; thread creation, send failures, or timeout produce nonzero status.
