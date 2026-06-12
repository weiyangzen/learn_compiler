# Research: sources/linux/samples/bpf/cookie_uid_helper_example.c

## Purpose
Demonstrates socket-cookie and socket-UID BPF helpers for per-socket traffic accounting via an xt_bpf iptables match.

## Important APIs/Data Structures
Defines `struct stats { uid, packets, bytes }`, global `map_fd` and `prog_fd`, raw BPF instructions using `bpf_insn.h`, and helpers `maps_create`, `prog_load`, `prog_attach_iptables`, `print_table`, `udp_client`, `finish`, and `usage`.

## Control Flow
`main` parses `-t` or `-s`, creates a hash map keyed by socket cookie, loads a socket-filter program, pins it, and attaches it through an iptables OUTPUT rule. Traffic mode repeatedly prints map contents until signaled; cookie mode creates UDP sockets, sends loopback packets, and verifies map stats using `SO_COOKIE`.

## Dependencies
Depends on libbpf, Linux BPF UAPI, iptables with xt_bpf object-pinned support, bpffs mount supplied by the wrapper script, UDP loopback networking, and `bpf_insn.h`.

## Integration Points
Wrapped by `run_cookie_uid_helper_example.sh` and built as `per_socket_stats_example` through the BPF Makefile. It demonstrates interactions among pinned BPF programs, iptables, socket helpers, and userspace map reads.

## Risks
The iptables command is constructed with `system`, cleanup is external to the C program, map key type is `uint32_t` while cookies are 64-bit in the helper path, and long pin paths are rejected by a fixed-size buffer. Root privileges and correct iptables version are required.

## Test/Build Signals
Build should link with libbpf. Runtime success is visible as packet/byte counters keyed by cookie and UID, and the `-s` mode should print ten UDP message/accounting updates.
