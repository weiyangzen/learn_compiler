# Research: sources/linux/tools/testing/selftests/bpf/progs/test_xdp.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_xdp.c` implements an XDP IPv4/IPv6 UDP tunnel transmit test that rewrites Ethernet/IP headers, updates counters, and redirects or transmits packets. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `_xdp_tx_iptunnel` (`xdp`).
- maps `rxcnt` (BPF_MAP_TYPE_PERCPU_ARRAY), `vip2tnl` (BPF_MAP_TYPE_HASH).
- types `vip`, `iptnl_info`.
- helpers/subprograms `count_tx`, `get_dport`, `set_ethhdr`, `handle_ipv4`, `handle_ipv6`.
- globals `_license`.

## Control Flow
The executable BPF entry points are `_xdp_tx_iptunnel` in `xdp`. Control starts in XDP section programs, validates `data`/`data_end` bounds before header access, then returns XDP actions such as pass, drop, tx, abort, or redirect depending on parsed packet state. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `stddef.h`, `string.h`, `linux/bpf.h`, `linux/if_ether.h`, `linux/if_packet.h`, `linux/ip.h`, `linux/ipv6.h`, `linux/in.h`, `linux/udp.h`, `linux/tcp.h`, `linux/pkt_cls.h`, `sys/socket.h`, and 2 more; local selftest headers `test_iptunnel_common.h`, `bpf_compiler.h`; BPF helpers or kfunc-style calls `bpf_htons`, `bpf_map_lookup_elem`, `bpf_ntohs`, `bpf_xdp_adjust_head`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions.

## Risks
Xdp tests are sensitive to strict `data_end` bounds checks and driver support for metadata, fragments, or redirect maps.

## Test and Build Signals
build should emit executable BPF sections for 1 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
