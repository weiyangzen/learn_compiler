# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/ip_check_defrag.c

## Purpose
Tests `BPF_F_NETFILTER_IP_DEFRAG` by sending fragmented IPv4 and IPv6 UDP messages across two namespaces and verifying reassembly before BPF netfilter processing.

## Important APIs/Data Structures
Uses `ip_check_defrag.skel.h`, generated fragment byte arrays from `ip_check_defrag_frags.h`, namespace names `defrag_ns0/ns1`, veth devices, `bpf_program__attach_netfilter()`, `struct bpf_netfilter_opts`, raw sockets, UDP server/client helpers, and BSS `shootdowns`.

## Control Flow
For each IP family, the test sets up two netns connected by veth, attaches the netfilter program in server namespace with defrag flag, starts a UDP server, opens raw TX and UDP RX sockets in client namespace, binds the RX port, sends three fragments, confirms no shootdowns, echoes the reassembled message from server to client, and checks received length.

## Dependencies
Requires `ip` tooling, network namespaces, veth, raw sockets, netfilter BPF attach support, IPv6 for v6 subtest, and fragment fixtures.

## Integration Points
Combines BPF netfilter hooks, kernel IP defragmentation, namespace networking, raw packet injection, and socket-level echo validation.

## Risks
Topology setup is privilege- and environment-sensitive. Cleanup must remove namespaces even on failure. Fragment fixtures must remain synchronized with address/port constants.

## Test/Build Signals
Passing signals include successful topology and attach, successful raw fragment sends, `shootdowns == 0`, server receive/send success, and client receive length matching `MAGIC_MESSAGE`.
