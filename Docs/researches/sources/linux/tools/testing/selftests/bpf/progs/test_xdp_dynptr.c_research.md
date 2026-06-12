# Research: sources/linux/tools/testing/selftests/bpf/progs/test_xdp_dynptr.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_xdp_dynptr.c` validates dynptr-based packet access from XDP programs, including reads, writes, slices, and boundary failures. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `_xdp_tx_iptunnel` (`xdp`).
- maps `rxcnt` (BPF_MAP_TYPE_PERCPU_ARRAY), `vip2tnl` (BPF_MAP_TYPE_HASH).
- types `vip`, `iptnl_info`.
- helpers/subprograms `count_tx`, `get_dport`, `set_ethhdr`, `handle_ipv4`, `handle_ipv6`.
- globals `_license`.
- macros/constants `tcphdr_sz`, `udphdr_sz`, `ethhdr_sz`, `iphdr_sz`, `ipv6hdr_sz`.

## Control Flow
The executable BPF entry points are `_xdp_tx_iptunnel` in `xdp`. Control starts in XDP section programs, validates `data`/`data_end` bounds before header access, then returns XDP actions such as pass, drop, tx, abort, or redirect depending on parsed packet state. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `stddef.h`, `string.h`, `stdbool.h`, `linux/bpf.h`, `linux/if_ether.h`, `linux/if_packet.h`, `linux/ip.h`, `linux/ipv6.h`, `linux/in.h`, `linux/udp.h`, `linux/tcp.h`, `linux/pkt_cls.h`, and 3 more; local selftest headers `test_iptunnel_common.h`, `bpf_kfuncs.h`; BPF helpers or kfunc-style calls `bpf_dynptr_from_xdp`, `bpf_dynptr_slice`, `bpf_dynptr_slice_rdwr`, `bpf_dynptr_write`, `bpf_htons`, `bpf_map_lookup_elem`, `bpf_ntohs`, `bpf_xdp_adjust_head`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions.

## Risks
Dynptr slices and reads require exact size and offset checks or verifier rejection/runtime mismatch is expected; xdp tests are sensitive to strict `data_end` bounds checks and driver support for metadata, fragments, or redirect maps.

## Test and Build Signals
build should emit executable BPF sections for 1 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
