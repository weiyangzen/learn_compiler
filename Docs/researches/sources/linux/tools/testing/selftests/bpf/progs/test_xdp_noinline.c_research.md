# Research: sources/linux/tools/testing/selftests/bpf/progs/test_xdp_noinline.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_xdp_noinline.c` implements a larger XDP tunnel and packet-processing test with noinline helpers to stress verifier call graph and packet bounds. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `balancer_ingress_v4` (`xdp`), `balancer_ingress_v6` (`xdp`).
- maps `vip_map` (BPF_MAP_TYPE_HASH), `lru_cache` (BPF_MAP_TYPE_LRU_HASH), `ch_rings` (BPF_MAP_TYPE_ARRAY), `reals` (BPF_MAP_TYPE_ARRAY), `stats` (BPF_MAP_TYPE_PERCPU_ARRAY), `ctl_array` (BPF_MAP_TYPE_ARRAY).
- types `flow_key`, `packet_description`, `ctl_value`, `vip_definition`, `vip_meta`, `real_pos_lru`, `real_definition`, `lb_stats`, `eth_hdr`, `icmp6hdr`, `icmphdr`.
- helpers/subprograms `rol32`, `jhash`, `__jhash_nwords`, `jhash_2words`, `calc_offset`, `parse_udp`, `parse_tcp`, `encap_v6`, `encap_v4`, `swap_mac_and_send`, `send_icmp_reply`, `send_icmp6_reply`, `parse_icmpv6`, `parse_icmp`, `get_packet_hash`, `get_packet_dst`, and 4 more.
- globals `_license`.
- macros/constants `__jhash_mix`, `__jhash_final`, `JHASH_INITVAL`.

## Control Flow
The executable BPF entry points are `balancer_ingress_v4` in `xdp`, `balancer_ingress_v6` in `xdp`. Control starts in XDP section programs, validates `data`/`data_end` bounds before header access, then returns XDP actions such as pass, drop, tx, abort, or redirect depending on parsed packet state. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `stddef.h`, `stdbool.h`, `string.h`, `linux/pkt_cls.h`, `linux/bpf.h`, `linux/in.h`, `linux/if_ether.h`, `linux/ip.h`, `linux/ipv6.h`, `linux/icmp.h`, `linux/icmpv6.h`, `linux/tcp.h`, and 3 more; local selftest headers `bpf_compiler.h`; BPF helpers or kfunc-style calls `bpf_htons`, `bpf_ktime_get_ns`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_ntohs`, `bpf_prog_run`, `bpf_xdp_adjust_head`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions.

## Risks
Xdp tests are sensitive to strict `data_end` bounds checks and driver support for metadata, fragments, or redirect maps.

## Test and Build Signals
build should emit executable BPF sections for 2 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
