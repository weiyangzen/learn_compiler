# Research: sources/linux/tools/testing/selftests/bpf/progs/xdp_synproxy_kern.c

## Purpose
This is a full BPF SYN proxy implementation for XDP and TC selftests. It validates TCP SYN-cookie generation/checking, conntrack lookup, packet resizing, checksum repair, and dual IPv4/IPv6 paths.

## Important APIs/Data Structures
Maps include `values` for MSS/window/TTL configuration and SYNACK counts, and `allowed_ports` for permitted destination ports. Key structures include local conntrack opts, `tcpopt_context`, and `header_pointers`. It declares kfuncs `bpf_xdp_ct_lookup`, `bpf_skb_ct_lookup`, and `bpf_ct_release`, and uses helpers for syncookies, checksums, tail adjustment, skb tail change, time, loops, and redirects.

## Control Flow
The common flow parses Ethernet/IP/TCP, performs conntrack lookup, rejects established connections, and requires exactly SYN or ACK. For SYN packets it grows the packet to a verifier-safe TCP option size, validates checksums, checks allowed ports, generates a raw syncookie, parses timestamp options, rewrites Ethernet/IP/TCP headers into a SYNACK, recalculates checksums, resizes the packet, increments the SYNACK counter, and transmits. ACK packets are checked against raw syncookie helpers and passed or dropped. `syncookie_xdp` returns XDP actions; `syncookie_tc` maps common return values to TC actions and redirects SYNACKs back to ingress ifindex.

## Dependencies
It depends on `vmlinux.h`, BPF conntrack kfuncs, raw TCP syncookie helpers, checksum helpers, XDP and TC packet mutation helpers, `bpf_loop`, and `bpf_compiler.h` loop/barrier macros.

## Integration Points
Userspace tests configure allowed ports and optional TCP/IP values via maps, attach the XDP or TC entry point, and observe SYNACK generation, ACK validation, drops, and counter increments.

## Risks
The parser does not support VLANs or IPv6 extension headers, which comments call out as bypass limitations. The code contains verifier-oriented volatile/barrier constructs that are easy to break during refactoring. Conntrack kfunc availability depends on kernel configuration.

## Test/Build Signals
Expected signals are successful BPF load with kfunc resolution, SYNACK counter increments for allowed SYNs, drops for blocked or malformed packets, pass for established/valid ACK flows, and correct XDP/TC action translation.
