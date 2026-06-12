# Research: sources/linux/samples/bpf/sock_example.c

## Purpose
Demonstrates hand-written socket filter bytecode that counts loopback packets by IPv4 protocol.

## Important APIs/Data Structures
Uses array map keyed by protocol number, raw `struct bpf_insn` program, verifier log buffer, `open_raw_sock`, and constants for TCP/UDP/ICMP.

## Control Flow
`main` launches a ping subprocess then calls `test_sock`. `test_sock` creates a map, loads a socket filter that reads `ip->protocol`, looks up the map entry, atomically increments it, attaches the program to a raw loopback socket, and prints protocol counts for ten seconds.

## Dependencies
Depends on libbpf, `bpf_insn.h`, `sock_example.h`, `bpf_util.h`, raw socket privileges, and loopback IPv4 traffic.

## Integration Points
Built as `sock_example`; shares `open_raw_sock` with other socket examples.

## Risks
The ping `FILE *` is not closed, and raw socket/program/map fds are left for process exit cleanup. The filter assumes IPv4 Ethernet header layout on loopback packet capture.

## Test/Build Signals
Successful run prints TCP/UDP/ICMP packet counters, with ICMP increasing during the generated ping.
