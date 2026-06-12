# Research: sources/linux/tools/testing/selftests/bpf/network_helpers.h

## Purpose

`network_helpers.h` declares common networking test helpers and inline checksum utilities for BPF selftests. It provides the shared packet structures, socket helper prototypes, namespace helper prototypes, TC attach declarations, and optional traffic-monitor interfaces.

## Important APIs and Data Structures

The header defines constants such as `MAGIC_VAL`, `NUM_ITER`, `VIP_NUM`, and `MAGIC_BYTES`; `struct network_helper_opts` for socket creation options; `struct ipv4_packet` and `struct ipv6_packet` test packet layouts; and the opaque `struct nstoken` and `struct tmonitor_ctx`. Inline helpers include `csum_fold()`, `csum_partial()`, `build_ip_csum()`, `csum_tcpudp_magic()`, `csum_ipv6_magic()`, `build_udp_v4_csum()`, and `build_udp_v6_csum()`.

## Control Flow

Most declarations are implemented in `network_helpers.c`. Inline checksum helpers accumulate 16-bit words, fold carries, and build IPv4/IPv6 UDP pseudo-header checksums from supplied packet headers. When `TRAFFIC_MONITOR` is not enabled, traffic monitor functions compile to no-op inline stubs.

## Dependencies

The header includes Linux Ethernet, packet, tun, IP, IPv6, TCP, UDP, socket, ethtool, and sockios headers, plus `<sys/socket.h>` and BPF endian helpers. It uses libbpf TC types through declarations in implementation consumers.

## Integration Points

BPF networking tests include this header to construct packet bytes that match BPF program expectations, create sockets and namespaces, attach TC programs, and optionally start packet capture. The extern `pkt_v4` and `pkt_v6` declarations bind to the concrete templates in `network_helpers.c`.

## Risks

Inline checksum code must match kernel checksum expectations; subtle endian or odd-length bugs would affect many packet-oriented tests. Traffic monitor stubs mean code may compile without capture support while silently losing diagnostics. Helper options expose callbacks, so callers must preserve fd ownership and error contracts.

## Test and Build Signals

Build signals are clean compilation across networking tests with and without `TRAFFIC_MONITOR`. Runtime signals come from dependent tests successfully sending packets with valid checksums, using namespace tokens safely, and attaching TC programs through the declared helpers.
